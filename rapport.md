

## Uppgift 2.1 – Lokal imagekontroll

Jag testade imagen `ghcr.io/usememos/memos:26.11.2` med Podman eftersom
Docker saknades på VM:en.

Ett första försök med OKD:s exempel-UID `1000700000` kunde inte starta på
grund av Podmans UID/GID-mappning. Därefter testade jag imagen med
UID/GID `10001:10001`, borttagna capabilities och `no-new-privileges`.
Containern visade status `Up` och loggade att Memos startade på port `5230`.

Testet använde SQLite. Det verifierar inte OKD:s slumpmässiga UID,
persistent lagring eller PostgreSQL-anslutningen. Dessa kontroller görs
i klustret.

Jag ändrade TZ från Europe/Stockholm till UTC och pushade ändringen. Argo CD synkade automatiskt. ConfigMap:ens hash-baserade namn ändrades, vilket ändrade Deploymentens pod-template och startade en ny Memos-podd. Med en vanlig ConfigMap med fast namn skulle podden inte startas om automatiskt när configvärdet ändrades.
