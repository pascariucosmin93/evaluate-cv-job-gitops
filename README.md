# Evaluate CV Job GitOps

Acest repo este singura sursa de adevar pentru Argo CD.

Fluxul este:

1. repo-ul aplicatiei `evaluate-cv-job` face build si push la imaginile Docker
2. workflow-ul din repo-ul aplicatiei actualizeaza tag-urile de imagine din acest repo
3. Argo CD urmareste doar acest repo si face sync automat in cluster

## Structura

- `argocd/applications/evaluate-cv-job.yaml` - manifestul Argo CD Application
- `clusters/production/evaluate-cv-job` - manifestele Kustomize pentru productie

## Bootstrap Argo CD

Adaugi repo-ul in Argo CD si aplici:

```bash
kubectl apply -f argocd/applications/evaluate-cv-job.yaml
```

## Observatii

- Argo CD trebuie sa aiba acces numai la acest repo GitOps
- repo-ul aplicatiei nu mai face deploy direct pe server
- tag-urile imaginilor se actualizeaza automat din workflow-ul repo-ului aplicatiei
