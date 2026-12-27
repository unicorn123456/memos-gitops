# Rapport – Memos i OKD

## Kort om lösningen
Jag har driftsatt Memos 26.11.2 och PostgreSQL 17 i namespace
student-ikbal-ismail-lerniastudent-se. Argo CD hämtar manifest från mitt
GitOps-repo och skapar resurserna i OKD. Memos och PostgreSQL använder egna
PVC:er. Databasen har ingen Route. Hemligheter skapas direkt i klustret och
finns inte i Git.

[Infoga ett kort Mermaid-diagram över GitOps-repo → Argo CD → OKD samt
användare → Route → Memos → PostgreSQL.]

## Tekniska val
Jag valde gp3-csi eftersom det är standard StorageClass. Jag använder en replika
och strategin Recreate eftersom PVC:erna är ReadWriteOnce. Memos har en
hälsokontroll på /healthz och PostgreSQL kontrolleras med pg_isready.
Resursbegränsningarna håller lösningen inom namespace-kvoten.

## Resultat från del 3

### 3.1 Konfiguration
Jag ändrade TZ från Europe/Stockholm till UTC. ConfigMap:ens hash-baserade
namn ändrades, vilket startade en ny Memos-podd. En vanlig ConfigMap med fast
namn skulle inte automatiskt starta om podden när värdet ändrades.

### 3.2 Uppgradering
Jag uppgraderade Memos från 26.11.2 till 26.11.3 i en egen branch och via
PR #1. Merge-commiten var 9aef7cd. Den nya versionen startade och
testanteckningen fanns kvar.

### 3.3 Backa
Jag backade merge-commiten med git revert -m 1. Revert-commiten blev 6da3456
och Argo CD driftsatte tillbaka version 26.11.2. Git revert backar inte
databasinnehåll eller ändringar i databasens tabellschema.

### 3.4 Driftändring
Jag skalade Deployment till noll repliker direkt i klustret. Argo CD
återställde automatiskt antalet till en och startade en ny podd.

### 3.5 Incident
Jag införde avsiktligt imagetaggen 0.0.0. Routern visade att appen var
otillgänglig, podden visade ImagePullBackOff och Argo CD visade Progressing
och senare Degraded. Med oc describe pod och oc get events hittade jag orsaken:
manifest unknown, eftersom taggen inte finns. Felet åtgärdades med revert-commit
2afed2b. Det hade kunnat stoppas genom att kontrollera imagetaggen före push.

## Automatisk CI/CD
Just nu väljer jag imagetagg manuellt i Git. Det kan automatiseras, men
automatisk driftsättning kräver säkerhetskopiering och en plan för
databas-migreringar.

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
