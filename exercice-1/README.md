# Exo 1 — Premier contact

**1.1**
```bash
docker pull nginx:alpine
```

**1.2**
```bash
docker run -d --name bob -p 8080:80 nginx:alpine
```

**1.3** `docker ps`

**1.4** Page d'accueil nginx par défaut.

**1.5**
```bash
docker logs bob
```

**1.6**
```bash
docker stop bob
docker ps -a
```
`docker ps` = conteneurs actifs seulement. `docker ps -a` = tous les conteneurs y compris arrêtés.

**1.7**
```bash
docker rm bob
```

**1.8** Ajouter `--rm` au `docker run`.
