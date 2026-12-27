# Projektets CI – Memos

Jag har granskat Memos vid commit `0146bafb6a1820c98aa0d482f4237f3068bc0d08`.

## 1.1 Flöde

Backend Tests och Frontend Tests startar vid push till `main` och pull request
mot `main`. Deras `paths`-filter gäller bara pull requests. Upgrade Smoke
startar vid relevanta pull requests, manuellt eller när Release anropar det.
Release startas av en giltig release-tagg eller `workflow_dispatch`.

```mermaid
flowchart LR
  PR[Pull request] --> BT[Backend Tests]
  PR --> FT[Frontend Tests]
  PR -->|relevanta filer| US[Upgrade Smoke]
  PUSH[Push till main] --> BT
  PUSH --> FT
  TAG[Release-tagg] --> REL[Release]
  REL --> P[prepare]
  REL --> U[upgrade-smoke]
  P --> F[build-frontend]
  U --> F
  F --> I[build-push]
  I --> M[merge-images]
  M --> X[Publicera image-taggar]
  I --> M[merge-images]
  M --> X[Publicera image-taggar]
```

Binärvägen är prepare + build-frontend → build-binaries → checksums → release.
Imagevägen är prepare + build-frontend → build-push → merge-images.
Vid manuell Release publiceras varken GitHub Release eller containerimagen.

## 1.2 Arbetsflödena

- Backend Tests: static-checks kontrollerar beroenden och kod med
    go mod tidy, go fix och golangci-lint. tests har grupperna store,
    server, internal och other. Tester och race detector fångar funktionella
    fel och samtidighetsproblem.
- Frontend Tests: lint, build och offline kontrollerar lintning,
    enhetstester, produktionsbygge och webbläsarfunktioner.
- Upgrade Smoke: testar installation, migration och uppgradering för SQLite,
    MySQL, MariaDB och PostgreSQL. Den testar även release-imagen och entrypointen.
- Release: prepare läser versionen. Övriga jobb bygger frontend, binärer,
    checksummor och Linux-images samt publicerar GitHub Release och image-taggar.

Ett misslyckat jobb gör workflowet misslyckat. Beroende jobb via needs
hoppar över, men oberoende jobb kan fortsätta. fail-fast: false betyder bara
att övriga matrix-jobb får fortsätta.

Release använder contents: read som standard, contents: write för GitHub
Release och packages: write för images. Docker Hub använder
DOCKER_HUB_USERNAME och DOCKER_HUB_TOKEN. GHCR använder github.actor
och github.token. Backend- och frontend-workflowen saknar egen
permissions-sektion.

Image-taggen kommer från release-taggen via release_version.sh. COMMIT
sparas i binärens versionsinformation, men image-taggen är inte commit-SHA.
En digest identifierar bildens exakta innehåll.

## 1.3 Dockerfilen

backend hämtar Go-beroenden och bygger Memos-binären. monolithic är den
färdiga körmiljön med Alpine, binären, entrypoint och nödvändiga bibliotek.
Go-verktyg, källkod och byggcache följer inte med i den färdiga imagen.

go.mod och go.sum kopieras före källkoden så att beroendelagret kan
cachelagras. Dockerfilen anger USER root, men entrypointen växlar normalt
till UID 10001. Med OKD:s tilldelade icke-root-UID måste datakatalogen redan
vara skrivbar. VOLUME skapar inte persistent lagring; det krävs en PVC.

## 1.4 CI och CD

CI testar och bygger koden. Continuous Delivery kan kräva ett manuellt
driftsättningsbeslut. Continuous Deployment driftsätter godkända ändringar
automatiskt.

Memos CI slutar vid en publicerad image. Min CD börjar med GitOps-repo och
Argo CD. Min lösning kräver dessutom Kubernetes-manifest, PostgreSQL, lagring,
hemligheter och Route. Projektets CI ska inte ha klusterinloggning eftersom
det bryter mot minsta behörighet.
## 1.5 Förbättringar

    SHA-pinna GitHub Actions. Problem: versions-taggar kan flyttas. Lösning:
    full commit-SHA. Kostnad: mer underhåll.
    Ange explicita minsta permissions. Problem: standardvärdet beror på
    repoinställningen. Lösning: explicit minsta behörighet. Kostnad: lite
    kontroll och underhåll.

## Källor

- [Backend Tests](https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/.github/workflows/backend-tests.yml)
- [Frontend Tests](https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/.github/workflows/frontend-tests.yml)
- [Upgrade Smoke](https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/.github/workflows/upgrade-smoke.yml)
- [Release](https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/.github/workflows/release.yml)
- [Dockerfile](https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/scripts/Dockerfile)
- [entrypoint.sh](https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/scripts/entrypoint.sh)
- [release_version.sh](https://github.com/usememos/memos/blob/0146bafb6a1820c98aa0d482f4237f3068bc0d08/scripts/release_version.sh)

