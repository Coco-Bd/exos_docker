# Exo 4 — Réseaux

**4.1** `docker network ls` → 3 réseaux par défaut : `bridge`, `host`, `none`.

**4.2**
```bash
docker network create mon-reseau
```

**4.3**
```bash
docker run -d --name toto --network mon-reseau nginx:alpine
```

**4.4**
```bash
docker run -it --name titi --network mon-reseau alpine sh
wget -qO- http://toto
```
On récupère la page nginx. Ça marche car les réseaux bridge perso ont un DNS intégré qui résout les noms de conteneurs.

**4.5**
```bash
docker run -it --name tata alpine sh
wget -qO- http://toto
# bad address 'toto'
```
Pas de DNS auto sur le réseau bridge par défaut, et les deux réseaux sont isolés.

**4.6**
```bash
docker network connect mon-reseau tata
```

**4.7**
```bash
docker stop toto titi tata
docker rm toto titi tata
docker network rm mon-reseau
```
