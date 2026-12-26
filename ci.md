# Projektets CI – Memos

Jag har granskat Memos vid commit `0146bafb6a1820c98aa0d482f4237f3068bc0d08`.
Källänkarna nedan pekar därför på exakt den version som jag har läst.

## 1.1 Flödet från kodändring till publicerad image

Backend Tests och Frontend Tests startar vid push till `main` och vid pull
request mot `main`. Deras `paths`-filter gäller endast pull requests. Upgrade
Smoke kan startas av Release, manuellt eller vid pull request när relevanta
filer för installation, databas-migration eller containerstart ändras.

Release startas när en release-tagg pushas eller manuellt med
`workflow_dispatch`. Vid en release tas versionsinformation fram, frontend och
binärer byggs samt containerbilder skapas. Till slut publiceras
versionsbaserade image-taggar.

```mermaid
flowchart TD
    PR[Pull request mot main] --> BT[Backend Tests]
    PR --> FT[Frontend Tests]
    PR -->|relevanta filer| US[Upgrade Smoke]
    PUSH[Push till main] --> BT
    PUSH --> FT
    MANUELL[Manuell körning] --> US

    BT --> SC[static-checks]
    BT --> TT["tests: store, server, internal, other"]
    FT --> FL[lint]
    FT --> FB[build]
    FT --> FO[offline]

    US --> MU[migration-upgrade]
    US --> RS[release-smoke]
    US --> EN[entrypoint]
```

När Release startas av en tagg ser beroendena mellan jobben ut så här:

```mermaid
flowchart TD
    TAG[Push av release-tag] --> REL[Release]
    REL --> US[upgrade-smoke]
    REL --> PREP[prepare]

    PREP --> FE[build-frontend]
    US --> FE

    PREP --> BB[build-binaries]
    FE --> BB

    PREP --> CS[checksums]
    BB --> CS

    PREP --> GH[Publish GitHub Release]
    BB --> GH
    CS --> GH

    PREP --> BP[build-push]
    FE --> BP

    PREP --> MI[merge-images]
    BP --> MI
    MI --> IMG["Publicera image-taggar i registren"]
```

Vid manuell körning med `workflow_dispatch` stoppas jobben `release`,
`build-push` och `merge-images` av deras `if`-villkor. Då publiceras alltså
varken GitHub Release eller containerimagen.

## 1.2 Arbetsflödena

### Backend Tests

[Backend-tests.yml][backend-triggers] startar vid push till `main` och vid pull
request mot `main`. Vid pull request används ett `paths`-filter för att
begränsa körningen till ändringar som kan påverka Go-koden, beroenden,
migrationer eller CI-konfigurationen. Filtret gäller inte vid push direkt till
`main`.

Jobbet [`static-checks`][backend-static] kontrollerar att `go.mod` och `go.sum`
är konsekventa efter `go mod tidy`, undersöker om `go fix` skulle ändra koden
och kör `golangci-lint`. Dessa kontroller fångar bland annat inkonsekventa
beroenden och vanliga statiska kodfel.

Jobbet [`tests`][backend-test-jobs] har fyra testgrupper: `store`, `server`,
`internal` och `other`. De testar lagret, servern, interna paket och övriga
paket. Flera testgrupper använder race detector för att upptäcka problem med
samtidiga åtkomster. Servertesterna startar även den riktiga servern och
kontrollerar routrarna. Coverage laddas endast upp vid push till `main`, och
en misslyckad coverage-uppladdning ska inte stoppa CI.

### Frontend Tests

[Frontend-tests.yml][frontend-triggers] startar vid push till `main` och vid
pull request mot `main` när relevanta frontend- eller CI-filer ändras.

Jobbet `lint` kör både `pnpm lint` och frontendens enhetstester. Jobbet `build`
kontrollerar att frontendens produktionsbygge fungerar. Jobbet `offline`
bygger servern, installerar Chromium med Playwright och kör tester för
ritningar, redaktörsstil och offline-funktioner. Dessa tester fångar bland
annat regressioner som inte alltid upptäcks av vanliga enhetstester. Samtliga
tre jobb beskrivs i [frontend-arbetsflödet][frontend-jobs].

### Upgrade Smoke

[Upgrade-smoke.yml][upgrade-triggers] kan anropas av Release med
`workflow_call`, startas manuellt eller köras vid pull request när filer som
kan påverka installation eller uppgradering ändras.

Jobbet `migration-upgrade` testar fresh install, migration och uppgradering för
SQLite, MySQL, MariaDB och PostgreSQL. `release-smoke` testar installationen
och uppgraderingen genom release-imagen, medan `entrypoint` testar
startskriptets hantering av miljövariabler och hemligheter. Dessa kontroller
skyddar mot fel som vanliga enhetstester kan missa, exempelvis att en gammal
databas inte kan öppnas efter en uppgradering. Jobben finns i
[upgrade-smoke-joben][upgrade-jobs].

### Release

[Release.yml][release-top] startas av push av en tagg som matchar projektets
taggmönster eller manuellt med `workflow_dispatch`. Taggen valideras av
`release_version.sh`.

Jobbet `prepare` tar fram versionsinformation, release-tag, serie,
förhandsversionsstatus och föregående stabil release.
`build-frontend` bygger frontendens release-filer och sparar dem som en
artifact. `build-binaries` bygger och paketerar binärer för Linux, macOS och
Windows. `checksums` skapar SHA-256-summor för paketen, och `release`
publicerar GitHub Release när dess beroenden har lyckats.

För containrarna bygger `build-push` Linux-bilder för AMD64, ARMv7 och ARM64.
Först pushas bilderna med digest. Därefter kombinerar `merge-images` digestarna
till en manifestlista och skapar de versionsbaserade taggarna. Arbetet beskrivs
i [release-byggena][release-binaries] och
[image-publiceringen][release-images].

### Vad händer när ett jobb misslyckas?

Ett misslyckat jobb gör att hela workflowet blir misslyckat, men oberoende
jobb kan fortsätta att köras. Jobb som har det misslyckade jobbet i `needs`
hoppar över. Om exempelvis `upgrade-smoke` misslyckas stoppas
`build-frontend`, vilket i sin tur hindrar imagepubliceringen.

`fail-fast: false` i en matris betyder att övriga matrisjobb får fortsätta
även om ett av dem misslyckas. Det betyder inte att matrisjobbet eller hela
workflowet blir godkänt.

`concurrency` med `cancel-in-progress: true` innebär att en ny körning för
samma workflow och ref kan avbryta den äldre körning som fortfarande körs.

### Behörigheter och hemligheter

Release har globalt `permissions: contents: read`. GitHub Release-jobbet får
dessutom `contents: write`, medan image-jobben får `contents: read` och
`packages: write` för att kunna publicera bilder.

Docker Hub-autentiseringen använder hemligheterna
`DOCKER_HUB_USERNAME` och `DOCKER_HUB_TOKEN`. Inloggningen till GHCR använder
`github.actor` och det automatiskt genererade `github.token`. Dessa värden
används för autentisering och skrivs inte ut i loggen. Behörigheterna framgår
av [release-konfigurationen][release-top] och
[image-jobben][release-images].

Backend- och frontend-workflowen har ingen egen uttrycklig
`permissions`-sektion i de filer jag har granskat.

### Image-tagg, digest och commit

`prepare` använder [release_version.sh][version-parse] för att tolka
release-taggen. `build-push` skickar `VERSION` och `COMMIT` som byggargument.
`COMMIT` infogas i binärens versionsinformation med Go:s linker-flags.

`merge-images` använder [`image-tags`][version-tags] för att skapa
versionsbaserade taggar. För en stabil release skapas även serie- och
`stable`-taggar. Image-taggen innehåller dock inte commit-SHA:n. En digest
identifierar bildens exakta innehåll, men inte direkt vilken källkodsch-commit
som använts. Commiten kan finnas i binärens versionsinformation, men det kräver
en separat kontroll.

## 1.3 Dockerfilen

[Dockerfile][docker-backend] har två steg. Det första steget, `backend`, använder
Go och Alpine som byggmiljö. Där installeras byggverktyg, Go-beroenden hämtas
och Memos-binären byggs med `CGO_ENABLED=0`. Version och commit infogas i
binären via linker-flags.

Att `go.mod` och `go.sum` kopieras före all källkod gör att lagret med
`go mod download` kan cachelagras när endast källkoden ändras. Därefter
kopieras källkoden och binären byggs. Frontend måste byggas före image-bygget
så att de statiska filerna finns i byggkatalogen.

Det andra steget, [`monolithic`][docker-final], använder en minimal Alpine-miljö.
Där installeras `tzdata`, `ca-certificates` och `su-exec`. Endast Memos-binären
och entrypointskriptet kopieras från byggsteget. Go-verktyget, källkoden,
beroendefilerna och byggcachen behöver inte följa med i den färdiga imagen.

Dockerfilen anger `USER root`, men
[entrypoint.sh][entrypoint-root] kontrollerar användar-ID:t. Om processen
startas som root ändras ägarskapet på datakatalogen och processen körs vidare
som användare `10001`.

I OKD kan containern i stället startas med ett tilldelat, icke-root-UID. Då
hoppar root-grenen över, och entrypointen kan inte använda `chown` eller
`su-exec` för att korrigera rättigheterna. Datakatalogen måste därför redan
vara skrivbar för poddens användare. `VOLUME /var/opt/memos` i Dockerfile
skapar inte persistent lagring i Kubernetes; det krävs en PVC.

Entrypointen kan även läsa `MEMOS_DSN` från antingen miljövariabeln
`MEMOS_DSN` eller filen som anges av `MEMOS_DSN_FILE`, men inte från båda samtidigt.
Det beskrivs i [entrypointens miljövariabelhantering][entrypoint-env].

## 1.4 Var slutar CI och var börjar CD?

CI omfattar allt som händer när en utvecklare pushar kod: tester körs, kod
analyseras och artefakter som binärer och containerbilder byggs.

Continuous Delivery innebär att mjukvaran är i ett driftsättningsbart tillstånd,
men att ett manuellt beslut kan krävas innan driftsättning. Continuous
Deployment innebär att ändringar som passerar pipeline automatiskt driftsätts
till produktion.

I Memos slutar CI i den här uppgiften när en testad containerimage finns i ett
register. Min CD börjar när jag väljer en exakt version i mitt GitOps-repo och
Argo CD driftsätter Kubernetes-manifesten till OKD. Det som saknas i Memos för
denna driftsättning är bland annat mina manifest, persistent lagring,
PostgreSQL-konfiguration, hemlighetshantering och Argo CD-sync.

Projektets GitHub Actions ska inte få inloggningsuppgifter till mitt kluster.
Det skulle bryta mot principen om minsta behörighet och kunna låta en
komprometterad tredjeparts-CI ändra klustret direkt. Driftsättningen ska i
stället gå genom mitt granskade GitOps-repo.

## 1.5 Granskning och förbättringsförslag

### 1. Pinna GitHub Actions till full commit-SHA

**Problem:** Versions-taggar som `actions/checkout@v6` kan flyttas till en annan
commit. Det gör beroendekedjan mindre förutsägbar och ökar supply chain-risken.

**Lösning:** Pinna actions till full commit-SHA och uppdatera dem kontrollerat.

**Kostnad:** Mer underhåll när actions ska uppdateras, men ingen betydande extra
byggtid.

### 2. Ange explicita behörigheter i fler workflow

**Problem:** Backend- och frontend-workflowen saknar egen
`permissions`-sektion. Då beror `GITHUB_TOKEN`:s behörigheter på repositoryts
standardinställning.

**Lösning:** Ange uttryckligen minsta nödvändiga behörighet, normalt
`contents: read`, och lägg bara till fler behörigheter när ett jobb verkligen
behöver dem.

**Kostnad:** Nästan ingen extra byggtid. Behovet av ändrade behörigheter måste
kontrolleras när workflowen förändras.

[backend-triggers]: https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/.github/workflows/backend-tests.yml#L2-L17
[backend-static]: https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/.github/workflows/backend-tests.yml#L19-L37
[backend-test-jobs]: https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/.github/workflows/backend-tests.yml#L38-L78
[frontend-triggers]: https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/.github/workflows/frontend-tests.yml#L2-L14
[frontend-jobs]: https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/.github/workflows/frontend-tests.yml#L16-L62
[upgrade-triggers]: https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/.github/workflows/upgrade-smoke.yml#L9-L41
[upgrade-jobs]: https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/.github/workflows/upgrade-smoke.yml#L42-L98
[release-top]: https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/.github/workflows/release.yml#L1-L20
[release-prepare]: https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/.github/workflows/release.yml#L21-L55
[release-frontend]: https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/.github/workflows/release.yml#L56-L73
[release-binaries]: https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/.github/workflows/release.yml#L74-L150
[release-images]: https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/.github/workflows/release.yml#L200-L312
[docker-backend]: https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/scripts/Dockerfile#L1-L23
[docker-final]: https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/scripts/Dockerfile#L25-L44
[entrypoint-root]: https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/scripts/entrypoint.sh#L11-L20
[entrypoint-env]: https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/scripts/entrypoint.sh#L21-L43
[version-parse]: https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/scripts/release_version.sh#L6-L17
[version-tags]: https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/scripts/release_version.sh#L89-L99
