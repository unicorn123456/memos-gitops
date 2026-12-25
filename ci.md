
# Projektets CI – Memos

Jag har granskat Memos på commit `0146bafb6a1820c98aa0d482f4237f3068bc0d08`.
Källänkarna nedan pekar därför på exakt den version som jag har läst.

## 1.1 Flödet från kodändring till image

Backend Tests och Frontend Tests startar vid push till `main` och vid pull
requests mot `main`. Deras `paths`-filter gör att irrelevanta ändringar inte
startar alla tester. Upgrade Smoke startar vid pull requests när ändringar kan
påverka installation, databasmigration eller containerstart.

```mermaid
flowchart LR
  PR[Pull request mot main] --> BT[Backend Tests]
  PR --> FT[Frontend Tests]
  PR -->|relevanta filer| US[Upgrade Smoke]
  PUSH[Push till main] --> BT
  PUSH --> FT
```

När en release-tag pushas startar Release-workflowet. Jobben nedan visar vilka
beroenden som finns mellan stegen:

```mermaid
flowchart LR
  TAG[Push av release-tag] --> REL[Release]
  REL --> SMOKE[upgrade-smoke]
  REL --> PREP[prepare]
  SMOKE --> FE[build-frontend]
  PREP --> FE
  FE --> BIN[build-binaries]
  FE --> BP[build-push]
  BIN --> SUM[checksums]
  SUM --> GH[Publish GitHub Release]
  BP --> MI[merge-images]
  MI --> REG[Publicerad image i GHCR]
```

Release kan också startas manuellt med `workflow_dispatch`. Då publiceras
varken GitHub Release eller containerimage, eftersom de jobben har ett
`if`-villkor som hindrar det.

## 1.2 Arbetsflödena

### Backend Tests

[backend-tests.yml][backend] startar vid push till `main` och pull request mot
`main`. Sökvägfiltret fokuserar på Go-kod, beroendefiler, migrationer och
relaterade CI-filer.

Jobbet `static-checks` kontrollerar att `go.mod` och `go.sum` är konsekventa
efter `go mod tidy`, undersöker `go fix -diff` och kör `golangci-lint`. Dessa
kontroller fångar bland annat inkonsekventa beroenden och vanliga statiska
kodfel.

Jobbet `tests` har matrisen `store`, `server`, `internal` och `other`.
Databaslagret, servern, interna paket och övriga paket testas separat.
Server- och interntesterna använder race detector, vilket kan upptäcka
data race-problem. Servertesterna startar även den riktiga servern och
kontrollerar routrarna. Coverage laddas endast upp vid push till `main`, och
en misslyckad coverage-uppladdning ska inte stoppa CI.

`static-checks` och `tests` är oberoende. Matrisjobben har
`fail-fast: false`, så ett misslyckat testgroup stoppar inte de övriga. Ett
misslyckat jobb gör ändå att hela workflowet blir misslyckat.

### Frontend Tests

[frontend-tests.yml][frontend] startar vid push till `main` och pull request
mot `main` när filer under `web/**`, `server/frontend/**` eller relaterade
CI-kataloger ändras.

Jobbet `lint` kör `pnpm lint` och enhetstesterna. Det fångar stilproblem och
funktionella regressioner i frontendkoden. Jobbet `build` kör `pnpm build`
och kontrollerar att produktionsbygget fungerar.

Jobbet `offline` bygger först servern, installerar Chromium via Playwright och
kör tester för ritningar, redaktörsstil och offline-funktioner. Dessa tester
skyddar mot regressioner som inte alltid upptäcks av enhetstesterna. Jobben är
oberoende av varandra, men ett misslyckat jobb gör workflowet misslyckat.

Setup-web-instansen installerar den av projektet valda pnpm-versionen, Node.js
24 och beroendena med `pnpm install --frozen-lockfile`. Det sistnämnda hindrar
att beroendelåset ändras under bygget.

### Upgrade Smoke

[upgrade-smoke.yml][upgrade] kan startas av Release via `workflow_call`, manuellt
eller vid pull request med relevanta sökvägar. Dess egen concurrency-group är
avsiktligt skild från releasen så att den inte avbryter föräldraworkflowet.

`migration-upgrade` testar fresh install, migration och uppgradering för SQLite,
MySQL, MariaDB och PostgreSQL. `release-smoke` testar installationen och
uppgraderingen genom release-imagen. `entrypoint` testar entrypointens
hantering av hemligheter. Dessa tester skyddar mot fel som vanliga enhetstester
kan missa, till exempel att en gammal databas inte kan öppnas efter en
uppgradering.

Om Upgrade Smoke misslyckas stoppas `build-frontend`, eftersom det jobbet har
`needs: [prepare, upgrade-smoke]`. Därefter stoppas även beroende bygg- och
publiceringsjobb.

### Release

[release.yml][release] startas av push av kalender-taggar som exempelvis
`26.11.2`, samt manuellt med `workflow_dispatch`. Taggar används i stället för
att publicera image vid varje kodändring.

`prepare` läser versionsinformationen och hämtar full historik och taggar.
`build-frontend` bygger frontend och laddar upp resultatet som en artifact.
`build-binaries` bygger och paketerar binärer för Linux, macOS och Windows.
`checksums` skapar SHA-256-summor för binärpaketen. `release` publicerar sedan
GitHub Release när alla dess beroenden har lyckats.

`build-push` bygger Linux-imagen för AMD64, ARMv7 och ARM64. Varje plattform
byggas och pushas först med digest. `merge-images` kombinerar digestarna till
en manifestlista och skapar versions-taggarnas image. För en stabil release
skapas även serie- och `stable`-taggar via
[release_version.sh][version].

Release har överst `permissions: contents: read`. GitHub Release-jobbet får
`contents: write`. Image-jobben får `contents: read` och `packages: write`.
Docker Hub-autentiseringen använder secrets `DOCKER_HUB_USERNAME` och
`DOCKER_HUB_TOKEN`. GHCR-inloggningen använder `github.actor` och det
automatiska `github.token`.

Versionen och commiten skickas som byggargumenten `VERSION` och `COMMIT`.
Commiten bakas in i binärens versionsinformation. Image-taggen är däremot
versionsbaserad, inte commit-baserad. Digest identifierar bildens exakta
innehåll.

Ett misslyckat jobb stoppar jobb som uttryckligen har det i `needs`. Oberoende
jobb kan fortsätta, så hela workflowets status måste kontrolleras.

## 1.3 Dockerfilen

[Dockerfile][dockerfile] har två steg.

Det första steget, `backend`, använder Go och Alpine som byggmiljö. Först
kopieras `go.mod` och `go.sum`, följt av `go mod download`. Därför kan
beroendelagret cachelagras när endast källkoden ändras. Därefter kopieras
källkoden och Memos-binären byggs med `CGO_ENABLED=0`. Version och commit
infogas i binären via linker-flags. Frontend måste byggas före detta steg
eftersom statiska filer behövs vid kompileringen.

Det andra steget, `monolithic`, använder en minimal Alpine-miljö med
`tzdata`, certifikat och `su-exec`. Endast Memos-binären och
entrypointskriptet kopieras från byggsteget. Go-verktyget, källkoden,
beroendefilerna och byggcachen följer inte med i den färdiga imagen.

Dockerfilen anger `USER root`. [entrypoint.sh][entrypoint] kontrollerar sedan
användar-ID:t. Om processen startas som root ändras ägarskapet på datakatalogen
och processen körs vidare som `MEMOS_UID` och `MEMOS_GID`, standard `10001`.

I OKD ska containern normalt köras med ett tilldelat icke-root-UID inom
restricted security context. Root-grenen och `su-exec` är därför inte en
pålitlig lösning i klustret. Datavolymens ägare och skrivrättigheter måste
verifieras och anpassas utan att använda `anyuid`.

## 1.4 Var slutar CI och var börjar CD?

CI testar och bygger koden och skapar ett releasbart artefakt, exempelvis en
containerimage. Continuous Delivery innebär att ändringen kan driftsättas, men
driftsättningen kan kräva ett manuellt beslut. Continuous Deployment innebär
att en godkänd ändring driftsätts automatiskt till produktion.

Memos har i dag CI för tester, binärer och imagepublicering. Det som saknas för
min driftsättning är Kubernetes-manifest, persistent lagring, PostgreSQL,
hemlighetshantering och en GitOps-baserad driftsättning med Argo CD.

Projektets GitHub Actions ska inte få inloggningsuppgifter till mitt kluster.
Det skulle ge det externa projektet skrivåtkomst till min miljö och bryta mot
principen om minsta behörighet. Min CD bör i stället styras separat från mitt
GitOps-repo.

## 1.5 Två förbättringsförslag

**1. Pinna GitHub Actions till commit-SHA.**  
Problemet är att versions-taggar som `@v6` kan ändras och utgör en
supply chain-risk. Lösningen är att använda full commit-SHA och uppdatera
pinningen kontrollerat. Kostnaden är mer underhåll vid varje versionsuppdatering,
men nästan ingen extra byggtid.

**2. Skanna imagen före publicering av release-tagg.**  
Problemet är att sårbarheter kan nå registret och senare klustret. Lösningen är
att lägga en genomsökning, exempelvis med Trivy, före `merge-images` och låta
den stoppa publiceringen vid vissa allvarliga fynd. Kostnaden är extra
skanningstid och underhåll av vilka fynd som ska stoppa en release.

[backend]: https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/.github/workflows/backend-tests.yml
[frontend]: https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/.github/workflows/frontend-tests.yml
[release]: https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/.github/workflows/release.yml
[upgrade]: https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/.github/workflows/upgrade-smoke.yml
[dockerfile]: https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/scripts/Dockerfile
[entrypoint]: https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/scripts/entrypoint.sh
[version]: https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/scripts/release_version.sh
