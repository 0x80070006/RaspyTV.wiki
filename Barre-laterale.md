# Barre latérale

<p align="center"><img src="images/barre-laterale.png" alt="Barre latérale" width="760"></p>

La barre latérale est accessible depuis **n'importe où** : l'accueil, une application ou même un jeu Moonlight. C'est une fenêtre GTK placée sur la couche « overlay » de Wayland (`layer-nav.py`), donc toujours au-dessus des autres fenêtres.

## L'ouvrir

| Moyen | Comportement |
| --- | --- |
| **Souris** : pointeur sur le bord gauche | Elle se déplie, puis se replie 6 s après le dernier mouvement, même si le pointeur reste posé sur le bord. Elle se replie aussi 0,8 s après que le pointeur l'a quittée. |
| **Manette** : bouton **Share** | Elle se déplie et prend le clavier. Les flèches parcourent les entrées et ✕ valide. Elle se replie après 4 s sans action, ou aussitôt avec Share ou ○. |

## Les entrées

| Entrée | Action |
| --- | --- |
| **Accueil** | Revient à l'accueil. L'entrée de la page affichée est mise en évidence. |
| **Apps** | Ouvre la liste des applications. |
| **Raccourcis** | Ouvre vos raccourcis web. |
| **Jeux** | Ouvre la liste des jeux Moonlight. |
| **🔉 / 🔊** | Baisse ou monte le volume du système. Un indicateur de volume s'affiche à l'écran. |
| **Réglages** | Ouvre les [Paramètres](Parametres). |

## Bon à savoir

- Au repos, seule une bande invisible de 20 px reste sur le bord gauche pour détecter le pointeur.
- Quand le [panneau rapide](Panneau-rapide) s'ouvre, la barre se replie.
