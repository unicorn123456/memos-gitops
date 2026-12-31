# Projektets CI – Memos

Jag har granskat Memos vid commit `0146bafb6a1820c98aa0d482f4237f3068bc0d08`.

## 1.1 Flödet

[Backend Tests][backend] och [Frontend Tests][frontend] startar vid push till
`main` och pull request mot `main`. Deras `paths`-filter gäller bara pull
requests. [Upgrade Smoke][upgrade] kan anropas av Release, startas manuellt
eller köras vid relevant pull request. [Release][release] startas av push av
en tagg som matchar mönstret eller manuellt med `workflow_dispatch`.

```mermaid
flowchart TD
  PR[Pull request] --> BT[Backend Tests]
  PR --> FT[Frontend Tests]
  PR -->|relevanta filer| US[Upgrade Smoke]
  PUSH[Push till main] --> BT
  PUSH --> FT
```

Upgrade Smoke har jobben `migration-upgrade`, `release-smoke` och `entrypoint`.

Vid release ser beroendena mellan jobben ut så här:

```mermaid
flowchart TD
  TAG[Release-tagg] --> R[Release]
  R --> P[prepare]
  R --> U[upgrade-smoke]
  P --> F[build-frontend]
  U --> F
  P --> B[build-binaries]
  F --> B
  P --> C[checksums]
  B --> C
  P --> G[GitHub Release]
  B --> G
  C --> G
  P --> I[build-push]
  F --> I
  P --> M[merge-images]
  I --> M
  M --> X[Publicera image-taggar]
```

Vid manuell Release publiceras varken GitHub Release eller containerimagen,
eftersom dessa jobb har ett `if`-villkor.

## 1.2 Arbetsflödena

- **Backend:** [statiska kontroller][backend-checks] kör `go mod tidy`,
  `go fix` och `golangci-lint`. `tests` har grupperna `store`, `server`,
  `internal` och `other`. Tester, race detector och servertester fångar
  funktionella fel, samtidighetsproblem och routerfel.
- **Frontend:** [lint][frontend-lint] kör kodgranskning och enhetstester,
  [build][frontend-build] skapar produktionsbygget och [offline][frontend-offline]
  kör webbläsar- och offline-tester.
- **Upgrade Smoke:** testar installation, migration och uppgradering för
  SQLite, MySQL, MariaDB och PostgreSQL. Den testar även release-imagen och
  entrypointens hantering av hemligheter.
- **Release:** `prepare` läser versionsinformation. Därefter byggs frontend,
  binärer och containerimages. `checksums` skapar SHA-256-summor, `release`
  publicerar GitHub Release och `merge-images` skapar image-taggarna.

Om ett jobb misslyckas blir workflowet misslyckat. Jobb som beror på det via
`needs` hoppar över, men oberoende jobb kan fortsätta. `fail-fast: false`
betyder att övriga matrix-jobb får fortsätta.

Release använder [standardbehörigheten][release-permissions] `contents: read`.
GitHub Release får `contents: write` och image-jobben `packages: write`.
Docker Hub använder hemligheterna `DOCKER_HUB_USERNAME` och
`DOCKER_HUB_TOKEN`, medan [GHCR][release-ghcr] använder `github.actor` och
`github.token`. Backend- och frontend-workflowen saknar egen
`permissions`-sektion.

Image-taggen härleds från release-taggen med [release_version.sh][version-parse].
För stabila releaser kan serie- och `stable`-taggar också skapas. `COMMIT`
sparas i binärens versionsinformation, men image-taggen är **inte** commit-SHA.
En [digest][version-tags] identifierar bildens exakta innehåll, inte direkt
vilken källkodsch-commit som användes.

## 1.3 Dockerfilen

[Dockerfile][dockerfile] har två steg. `backend` är byggmiljön som hämtar
beroenden och bygger Memos-binären. `monolithic` är den färdiga, mindre
körmiljön med Alpine, binären, entrypoint och nödvändiga bibliotek.

Go-verktyg, källkod och byggcache behöver inte följa med i den färdiga imagen.
Att [go.mod och go.sum kopieras först][docker-copy] gör att beroendelagret kan
cachelagras när endast källkoden ändras. Frontend måste byggas före Go-bygget
så att statiska filer finns tillgängliga.

Dockerfilen anger [USER root][docker-user]. Om entrypointen startas som root
ändras ägarskapet och processen körs vidare som UID/GID `10001`. Med OKD:s
tilldelade icke-root-UID hoppas root-grenen över, och datakatalogen måste redan
vara skrivbar. [VOLUME][docker-volume] skapar inte persistent lagring i
Kubernetes; det krävs en PVC.

## 1.4 Var slutar CI och var börjar CD?

CI testar och bygger koden. Continuous Delivery innebär att resultatet kan
driftsättas, men ett manuellt beslut kan krävas. Continuous Deployment
driftsätter godkända ändringar automatiskt.

Memos CI slutar vid en publicerad image. Min CD börjar med mitt GitOps-repo
och Argo CD. Min lösning kräver dessutom Kubernetes-manifest, PostgreSQL,
lagring, hemligheter och Route. Projektets CI ska inte ha klusterinloggning
eftersom det bryter mot minsta behörighet.

## 1.5 Förbättringsförslag

1. **SHA-pinna GitHub Actions.** Problem: versions-taggar kan flyttas till en
   annan commit. Lösning: använd full commit-SHA. Kostnad: mer underhåll.
2. **Ange explicita minsta `permissions`.** Problem: standardvärdet beror på
   repoinställningen. Lösning: ange endast nödvändiga behörigheter och testa
   workflowen. Kostnad: lite kontroll och underhåll.

- [Backend Tests – triggers](https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/.github/workflows/backend-tests.yml#L3)
- [Backend Tests – statiska kontroller](https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/.github/workflows/backend-tests.yml#L22)
- [Frontend Tests – triggers](https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/.github/workflows/frontend-tests.yml#L3)
- [Frontend Tests – lint](https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/.github/workflows/frontend-tests.yml#L19)
- [Frontend Tests – build](https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/.github/workflows/frontend-tests.yml#L37)
- [Frontend Tests – offline](https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/.github/workflows/frontend-tests.yml#L51)
- [Upgrade Smoke – workflow_call](https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/.github/workflows/upgrade-smoke.yml#L12)
- [Release – triggers](https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/.github/workflows/release.yml#L3)
- [Release – prepare](https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/.github/workflows/release.yml#L27)
- [Release – permissions](https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/.github/workflows/release.yml#L15)
- [Release – Docker Hub](https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/.github/workflows/release.yml#L264)
- [Release – GHCR](https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/.github/workflows/release.yml#L272)
- [release_version.sh – parse_release_tag](https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/scripts/release_version.sh#L8)
- [release_version.sh – image-tags](https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/scripts/release_version.sh#L97)
- [Dockerfile](https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/scripts/Dockerfile)
- [Dockerfile – dependency files](https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/scripts/Dockerfile#L8)
- [Dockerfile – go build](https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/scripts/Dockerfile#L22)
- [Dockerfile – USER root](https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/scripts/Dockerfile#L44)
- [Dockerfile – VOLUME](https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/scripts/Dockerfile#L50)
- [entrypoint.sh](https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/scripts/entrypoint.sh#L10)

## Källor

- [Backend Tests](https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/.github/workflows/backend-tests.yml)
- [Frontend Tests](https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/.github/workflows/frontend-tests.yml)
- [Upgrade Smoke](https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/.github/workflows/upgrade-smoke.yml)
- [Release](https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/.github/workflows/release.yml)
- [Dockerfile](https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/scripts/Dockerfile)
- [entrypoint.sh](https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/scripts/entrypoint.sh)
- [release_version.sh](https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/scripts/release_version.sh)
