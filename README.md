# Memos GitOps

Driftsätter Memos och PostgreSQL i OKD med Kustomize och Argo CD.

## Förberedelser

- Logga in med `oc` och välj ett tomt namespace.
- Kontrollera att Argo CD-projektet har samma namn som namespace och tillåter repot och destinationen.
- Kontrollera att StorageClass `gp3-csi` finns.

## 1. Klona repot

```bash
git clone https://github.com/unicorn123456/memos-gitops.git
cd memos-gitops
```

## 2. Värden för denna installation

Namespace och Argo CD-projekt: `student-ikbal-ismail-lerniastudent-se`  
repoURL: `https://github.com/unicorn123456/memos-gitops.git`  
MEMOS_INSTANCE_URL: `https://memos-student-ikbal-ismail-lerniastudent-se.apps.okd.cloud2.se`  
Route host: `memos-student-ikbal-ismail-lerniastudent-se.apps.okd.cloud2.se`  
fsGroup: `1001330000`

Om du installerar i ett annat namespace måste namespace, Route, MEMOS_INSTANCE_URL
och fsGroup kontrolleras och ändras vid behov. repoURL ändras endast om du
använder en egen fork.

## 3. Skapa Secret

Byt `NS` om du använder ett annat namespace. Filen `hemligt.env` ska ligga utanför repot.

```bash
export NS=student-ikbal-ismail-lerniastudent-se
oc project "$NS"

umask 077
DBPASS="$(openssl rand -hex 32)"

printf 'POSTGRES_USER=memos\nPOSTGRES_PASSWORD=%s\nPOSTGRES_DB=memos\nMEMOS_DSN=postgres://memos:%s@memos-db:5432/memos?sslmode=disable\n' \
  "$DBPASS" "$DBPASS" > ../hemligt.env

chmod 600 ../hemligt.env
oc create secret generic memos-secret -n "$NS" \
  --from-env-file=../hemligt.env

unset DBPASS
rm -f ../hemligt.env
```

## 4. Kontrollera manifesten och starta Argo CD

```bash
oc kustomize k8s >/dev/null
oc apply -f argocd/application.yaml
```

Applicera inte `k8s/` direkt. Argo CD ansvarar för dessa resurser.

## 5. Kontrollera driften

```bash
oc get application memos -n "$NS"
oc get pods,pvc -n "$NS"
oc get route memos -n "$NS"
```

Vänta på `Synced/Healthy`, `Running` och `Bound`. Öppna Route med HTTPS och skapa Memos första administratörskonto direkt. Spara inga lösenord eller tokens i Git.
