# Memos GitOps

Driftsätter Memos och PostgreSQL i OKD med Kustomize och Argo CD.

## Förberedelser

- Logga in med `oc` och välj ett tomt namespace.
- Kontrollera i Argo CD att ett projekt finns med samma namn som
  namespace. Projektet ska tillåta repot och destinationen.
- StorageClass `gp3-csi` måste finnas.

## 1. Klona och anpassa

Forka eller klona repot:

```bash
git clone https://github.com/unicorn123456/memos-gitops.git 
cd memos-gitops
