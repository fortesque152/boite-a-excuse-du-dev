# La boîte à excuses du dev

TP3 Automatisation — BUT INFO 3. Suivez l'énoncé du TP.

> **À compléter par l'équipe** (voir l'énoncé du TP).

## Équipe

| Nom           | Rôle  |
| ------------- | ----- |
| Corona Nikola | Admin |
| Lupo Loic     | DEV   |

## Production

URL : http://localhost:3000

## Lancer le projet en local

`.env.local`, `npm install`, `sudo apt update`,`npm run dev`.\_

## Tests à la main

Pour chaque fonctionnalité : « conforme » ou « écart constaté » (décrivez l'écart).

| Fonctionnalité             | Local                                           | Production                                     |
| -------------------------- | ----------------------------------------------- | ---------------------------------------------- |
| F1 — Lister les excuses    | OUI                                             | OUI                                            |
| F2 — Ajouter une excuse    | Fonctionne et s'affiche en premier              | Fonctionne et s'affiche en premier             |
| F3 — Voter                 | Le texte doit faire entre 10 et 200 caractères. | Le texte doit faire entre 10 et 200 caractères |
| F5 — Dégainer une excuse   | OUI                                             | OUI                                            |
| F6 — Filtrer par catégorie | OUI                                             | OUI                                            |

## Réponses aux questions de la partie 1

Question 1 )

Oui, les excuses sont toujours présentes après la suppression et la recréation du conteneur. C'est grâce au volume excuses-data qui conserve les données indépendamment du conteneur. Les données ne sont donc pas supprimées avec le conteneur

Question 2 )

Le fichier .env.local n'apparaît pas dans git status car il est ignoré par le .gitignore.
C'est le fichier .env.example qui est commité. Il sert de modèle pour que chaque membre de l'équipe puisse créer son propre fichier .env.local et renseigner ses paramètres

## Capture : fusion bloquée par la CI

![alt text](image.png)
