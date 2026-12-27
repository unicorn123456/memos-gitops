# Memos GitOps

Driftsätter Memos och PostgreSQL i OKD med Kustomize och Argo CD.

## Förberedelser

- Logga in med `oc` och välj ett tomt namespace.
- Kontrollera att Argo CD-projektet har samma namn som namespace och tillåter repot och destinationen.
- StorageClass `gp3-csi` måste finnas.

## Installation

1. Klona repot. Ersätt `student-ikbal-ismail-lerniastudent-se` med ditt namespace i:
   - `argocd/application.yaml`
   - `k8s/kustomization.yaml`
   - `k8s/app.yaml`

   Uppdatera även Route-host och `MEMOS_INSTANCE_URL`. Ändra `repoURL` om du använder en egen fork.

2. Skapa Secret utanför repot:

   ```bash
   export NS=mitt-namespace
   umask 077
   DBPASS="$(openssl rand -hex 32)"
   printf 'POSTGRES_USER=memos\nPOSTGRES_PASSWORD=%s\nPOSTGRES_DB=memos\nMEMOS_DSN=postgres://memos:%s@memos-db:5432/memos?sslmode=disable\n' "$DBPASS" "$DBPASS" > ../hemligt.env
   chmod 600 ../hemligt.env
   oc create secret generic memos-secret -n "$NS" --from-env-file=../hemligt.env
   unset DBPASS
   ```

3. Kontrollera manifesten:

   ```bash
   oc kustomize k8s >/dev/null
   ```

4. Låt Argo CD skapa resurserna:

   ```bash
   oc apply -f argocd/application.yaml
   ```

   Använd inte `oc apply -f k8s`; Argo CD ansvarar för dessa resurser.

5. Kontrollera driften:

   ```bash
   oc get application memos -n "$NS"
   oc get pods,pvc -n "$NS"
   oc get route memos -n "$NS"
   ```

   Vänta på `Synced/Healthy`, `Running` och `Bound`. Öppna Route med HTTPS och skapa Memos administratörskonto direkt. Spara inga lösenord i Git.
