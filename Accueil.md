# Accueil

![Accueil](images/accueil.png)

## En haut

- **RaspyTV et la date**, à gauche.
- **Horloge, météo et état du réseau** à droite (« En ligne », ou hors ligne avec la dernière météo connue). L'horloge et la météo s'affichent ou se masquent dans [Paramètres → Accueil](Parametres#accueil).

## Le bandeau

Chaque jour, sept films de la médiathèque Jellyfin sont tirés au sort et défilent en grand. Le tirage dépend de la date, dans le fuseau de `timezone` : les mêmes films reviennent toute la journée, même après un redémarrage. **▶ Lecture** lance le film dans Jellyfin, et les tirets en bas à droite indiquent la position dans le bandeau.

## Les rangées

![Applications et jeux](images/accueil-applications-jeux.png)

| Rangée | Contenu |
| --- | --- |
| **Continuer** | Films et épisodes commencés dans Jellyfin, avec une barre de progression. Le titre de la série et l'épisode (S1 E7) sont indiqués. |
| **Récemment ajoutés** | Dernières entrées de la médiathèque. |
| **Applications** | Jellyfin, NouTube, NouTube Music, Twitch, Dashboard, Immich, vos raccourcis, Mode Tableau, « Ajouter un raccourci » et Paramètres. |
| **Jeux** | Jeux publiés par le PC dans Sunshine, avec le nombre de jeux et la plateforme à droite. |

Toutes les tuiles ont le même format 16:9, cinq par ligne. Un point vert signale une application déjà ouverte : elle reprend là où vous l'aviez laissée.

## Applications ouvertes et mémoire

Chaque application garde sa page et sa session tant qu'elle reste en mémoire. Au-delà de la limite fixée dans [Paramètres → Applications](Parametres#applications) (4 par défaut, de 2 à 6), la moins récemment utilisée est fermée. **NouTube Music** fait exception : elle continue de jouer pendant que vous naviguez ailleurs.

## Ajouter un raccourci

« Ajouter un raccourci » demande un nom et une adresse web. L'icône est récupérée automatiquement. Le raccourci s'ouvre ensuite comme les autres applications, dans sa propre vue isolée.

## Mode Tableau

La tuile **Mode Tableau** affiche un diaporama plein écran avec les images de `assets/art/`, pour quand la TV ne sert pas. Les images changent toutes les 5 minutes, et un clic ou Échap ramène à l'accueil.

## Se déplacer

- **Flèches / croix directionnelle** : passer de tuile en tuile, y compris d'une rangée à l'autre.
- **Entrée / ✕** : ouvrir.
- **Échap / ○** : revenir.
