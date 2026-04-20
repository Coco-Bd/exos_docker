# Exo 3 — Volumes

**3.1** Le fichier n'existe plus — le filesystem d'un conteneur est éphémère, tout ce qui est écrit dedans disparaît à sa suppression.

**3.2**
```bash
docker run -d -p 8080:80 -v $(pwd)/html:/usr/share/nginx/html nginx:alpine
```
Modif de `index.html` depuis l'hôte → changement visible dans le navigateur sans redémarrer le conteneur. C'est le principe du bind mount.

**3.3**
```bash
docker volume create mes-donnees
```

**3.4**
```bash
docker run -it --rm -v mes-donnees:/data alpine sh
# echo "je survis" > /data/persistant.txt
```

**3.5** Le fichier est toujours là dans le nouveau conteneur. Les volumes nommés sont indépendants du cycle de vie des conteneurs.

**3.6**
```bash
docker volume ls
```
Docker stocke les données dans `/var/lib/docker/volumes/mes-donnees/_data` (le `_data` c'est le sous-dossier que Docker crée dans chaque volume).

**3.7**
```bash
docker volume rm mes-donnees
```
Si un conteneur référence encore le volume (même arrêté), Docker refuse la suppression. Il faut d'abord supprimer les conteneurs concernés.
