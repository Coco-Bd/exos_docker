# Exo 2 — Première image

## Réponses

**2.3**
```bash
docker build -t mon-site:v1 .
```

**2.4**
```bash
docker run --rm -p 9090:80 mon-site:v1
```

**2.5** `mon-site:v1` fait ~47 Mo, quasi identique à `nginx:alpine` (le HTML ajouté est négligeable).

**2.6** `docker history mon-site:v1` → 2 layers ajoutés (COPY + EXPOSE).

**2.7** Après modif du h1 et rebuild en `mon-site:v2` : le layer `FROM nginx:alpine` vient du cache, le `COPY` est réexécuté car le fichier a changé.

**2.8**
```bash
docker rmi mon-site:v1
```
