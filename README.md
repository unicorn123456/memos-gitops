# Memos GitOps

Detta repository innehåller GitOps-manifest, genomgång av Memos CI
samt dokumentation av driftsättningen i kursens OKD-kluster.

- `ci.md` – förklaring av projektets CI
- `rapport.md` – tekniska val, tester och resultat
- `argocd/` – Argo CD Application
- `k8s/` – Kustomize-manifest

## Uppgift 2.1 – Lokal imagekontroll

Jag testade imagen `ghcr.io/usememos/memos:26.11.2` med Podman eftersom
Docker saknades på VM:en.

Första försöket med OKD:s exempel-UID `1000700000` kunde inte starta på
grund av Podmans UID/GID-mappning i rootless-miljön. Containern startade
alltså inte och felet berodde inte på Memos.

Därefter testade jag imagen med UID/GID `10001:10001`, borttagna
capabilities och `no-new-privileges`. Containern visade status `Up` och
loggade att Memos `26.11.2` startade på port `5230`. Datakatalogen var
`/var/opt/memos`. Testcontainern togs bort efteråt.

Testet visar att imagen kan starta lokalt med användare `10001`. Det
verifierar inte OKD:s slumpmässiga UID, persistent lagring eller
PostgreSQL-anslutningen. Dessa kontroller görs i klustret. Det lokala
testet använde SQLite, medan den färdiga driftsättningen ska använda
PostgreSQL.
