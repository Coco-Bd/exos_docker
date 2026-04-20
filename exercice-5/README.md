# Exo 5 — Flask containerisé

## Réponses

**5.3 — Pourquoi copier `requirements.txt` en premier ?**

Si on copie tout d'un coup (`COPY . .`) puis on installe, la moindre modif de `app.py` invalide le cache du `pip install`. En copiant `requirements.txt` seul d'abord, le layer du `pip install` est réutilisé tant que les dépendances ne changent pas.

**5.4**
```bash
docker build -t flask-app:v1 .
```

**5.5**
```bash
docker run -d -p 5000:5000 -e APP_ENV=production flask-app:v1
```
On voit bien "Environnement : production" sur `/`.

**5.6** Sans `APP_ENV`, affiche "développement" — c'est la valeur par défaut dans `os.environ.get("APP_ENV", "développement")`.

**5.7** ~160 Mo. Pour réduire : utiliser un multi-stage build, ou passer sur `python:3.12-alpine`.
