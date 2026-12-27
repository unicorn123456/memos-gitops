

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

Jag ändrade Deployment memos från en till noll repliker direkt i klustret med oc scale för att testa Argo CD:s självläkning. Jag återställde inte skalningen manuellt. Vid första kontrollen cirka en minut senare visade Deployment 1/1, en ny Memos-podd var Running, och Application visade Synced och Healthy. Argo CD:s automatiska sync återställde alltså antalet repliker. Applikationen var tillfälligt otillgänglig under testet

3.2: Uppgradering från 26.11.2 till 26.11.3 genomfördes i branchen upgrade-memos-26.11.3 och PR #1. Merge-commiten var 9aef7cd. Den nya imagen och den kvarvarande testanteckningen kontrollerades.
3.3: Rollback genomfördes med git revert -m 1 --no-edit 9aef7cd, vilket skapade commit 6da3456. Argo CD synkade därefter tillbaka till image 26.11.2. git revert backar Git-konfigurationen, men inte databasinnehåll eller en eventuell databas-schemaändring.
3.5 – incidentrapport: Commit ab913db införde avsiktligt imagetaggen 0.0.0. Routern visade att applikationen inte var tillgänglig, podden visade 0/1 ImagePullBackOff, och Argo CD visade först Synced/Progressing och senare Degraded. Med oc get application, oc get pods, oc describe pod och oc get events hittades orsaken: registret svarade “manifest unknown”, eftersom taggen inte finns. Felet åtgärdades med revert-commit 2afed2b. Felet hade kunnat stoppas genom att kontrollera att imagetaggen finns i registret före push.
