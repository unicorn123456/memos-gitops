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

## 2. Anpassa konfigurationen

I detta repo används namespace `student-ikbal-ismail-lerniastudent-se`.

Om du använder ett annat namespace ändrar du:

- `metadata.namespace`, `spec.project` och `destination.namespace` i `argocd/application.yaml`.
- `namespace` och `MEMOS_INSTANCE_URL` i `k8s/kustomization.yaml`.
- Route host i `k8s/app.yaml`.
- `repoURL` om du använder en egen fork.

Kontrollera även `fsGroup` i `k8s/app.yaml` och `k8s/postgres.yaml`. Värdet `1001330000` gäller för det nuvarande namespace och ska inte återanvändas utan kontroll i ett annat namespace.

För ditt namespace är webbadressen:

```text
https://memos-student-ikbal-ismail-lerniastudent-se.apps.okd.cloud2.se/
```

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
