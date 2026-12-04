# Liste de tâches

Application web de suivi de tâches en HTML, CSS et JavaScript.
On peut ajouter une tâche, la barrer d'un clic et voir le nombre de tâches restantes.
## Répartition des rôles

Projet réalisé seule : j'assure les quatre rôles.

| Rôle | Branche | Fichier | Responsable |
|------|---------|---------|-------------|
| M1 HTML | feature-html | index.html | SANDRICA|
| M2 CSS | feature-css | style.css | SANDRICA|
| M3 JavaScript | feature-js | script.js | SANDRICA |
| M4 Intégration | feature-readme | README.md | SANDRICA|
## Utilisation
Ouvrir le fichier index.html dans un navigateur, saisir une tâche puis cliquer sur « Ajouter ».
## Fonctionnalités
- Ajouter une tâche (un champ vide est ignoré)
- Barrer une tâche d'un clic
- Compter les tâches restantes
## Intégration continue
![CI](https://github.com/Sandrica23/groupe-04-taches2/actions/workflows/ci.yml/badge.svg)

## Docker
```
docker compose up -d --build
docker compose down
```
Application disponible sur http://localhost:8080
