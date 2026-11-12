# Paramètres

On les ouvre par la tuile **Paramètres**, par **Réglages** dans la [barre latérale](Barre-laterale) ou par le bouton **Options** de la manette. Ils sont rangés en cinq onglets.

## Se déplacer

La page a deux colonnes : les onglets à gauche, les réglages à droite.

| Touche | Action |
| --- | --- |
| ↑ ↓ | Restent dans la colonne : on change d'onglet ou de réglage |
| → depuis un onglet | Entre dans le réglage situé en face |
| ← depuis un réglage | Va au contrôle voisin sur la même ligne, sinon revient à l'onglet actif |
| Entrée sur un onglet | Affiche l'onglet, et le focus reste dessus |
| Entrée sur un interrupteur | L'active ou le désactive |
| ‹ › sur un curseur | Règlent la valeur |
| Échap | Revient à l'accueil |

## Affichage

![Affichage](images/parametres-affichage.png)

| Réglage | Effet |
| --- | --- |
| **Thème** | Sombre, Clair ou Automatique. |
| **Arrière-plan** | Fond de l'écran d'accueil : couleur unie, image ou vidéo de `assets/backgrounds/`. |
| **Réduire les animations** | Interface plus sobre et plus légère pour le Pi. |
| **Heure au format 24 h** | 19:42 ou 7:42 PM. |

## Accueil

![Accueil](images/parametres-accueil.png)

| Réglage | Effet |
| --- | --- |
| **Météo** | Température et temps en haut à droite. La ville et sa position se règlent dans [Configuration](Configuration). |
| **Horloge** | Heure en haut à droite. |
| **Applications récentes** | Raccourcis vers les dernières applications ouvertes. |

## Son

![Son](images/parametres-son.png)

| Réglage | Effet |
| --- | --- |
| **Sortie audio** | Choix de la sortie du système : HDMI, jack, casque USB ou Bluetooth. Un casque Bluetooth jumelé apparaît dès qu'il est allumé. |
| **Volume du système** | Volume PipeWire / PulseAudio de la sortie active. |
| **Actualiser les appareils** | Relit la liste des sorties, par exemple après avoir allumé un casque. |
| **Sons d'interface** | Petits sons à la navigation. |
| **Volume des bruitages** | Volume de ces sons, indépendant du volume du système. |

## Applications

![Applications](images/parametres-applications.png)

- **Applications ouvertes** : chaque application en arrière-plan a un bouton **Fermer**, et **Fermer toutes les applications** les ferme d'un coup.
- **Applications gardées en mémoire** : de 2 à 6. Au-delà, la moins récente est fermée, mais sa session est conservée.

## Système

![Système](images/parametres-systeme.png)

- **Raspberry Pi** : nom de la machine, processeur, mémoire, température, espace disque libre, applications en mémoire et version de RaspyTV.
- **Alimentation** : **Redémarrer** et **Éteindre**.

![Confirmation](images/confirmation-alimentation.png)

Chaque action d'alimentation demande une confirmation, et le focus part sur **Annuler**. Ces actions nécessitent une règle sudo (voir [Installation](Installation#4-autoriser-redémarrer--éteindre)).
