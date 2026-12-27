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
