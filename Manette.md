# Manette PS4 et clavier

## Clavier et télécommande

RaspyTV se pilote entièrement au clavier. Une télécommande HDMI-CEC ou un clavier sans fil suffit.

| Touche | Action |
| --- | --- |
| Flèches | Se déplacer : tuiles, onglets, réglages, et liens dans les sites web (`tv-input-adapter.js`) |
| `Entrée` | Valider |
| `Échap` | Revenir, fermer une fenêtre |
| `Home` ou `Ctrl+Alt+H` | Accueil |
| `Ctrl+Alt+Shift+Q` | Quitter RaspyTV |

## Manette DualShock 4

La manette passe par le service `telecomhand-gamepad` du projet **[TelecomHand](https://github.com/0x80070006/TelecomHand)**. Ce service transforme la manette en télécommande et parle à RaspyTV par le [socket de commande](Socket-de-commande).

### L'associer (une seule fois)

Maintenez **Share + PS** jusqu'à ce que la barre lumineuse clignote, puis :

```text
bluetoothctl
power on
agent on
default-agent
scan on
pair XX:XX:XX:XX:XX:XX
trust XX:XX:XX:XX:XX:XX
connect XX:XX:XX:XX:XX:XX
scan off
exit
```

`XX:XX:XX:XX:XX:XX` est l'adresse affichée pour « Wireless Controller ». Ensuite, un appui sur **PS** rallume la manette et la reconnecte.

### Boutons

| Manette | Action |
| --- | --- |
| Croix directionnelle | Passer d'un élément à l'autre ; dans une vidéo, ‹ › reculent ou avancent de 10 s |
| ✕ | Valider (clic gauche si le joystick vient de servir) |
| ○ | Retour |
| □ | Lecture / pause |
| △ | Commandes du lecteur pendant une vidéo, sinon recherche du site |
| **PS**, appui bref | Accueil ; un second appui revient à la page quittée |
| **PS**, maintenu 1 s | [Panneau rapide](Panneau-rapide) |
| **Options** | [Paramètres](Parametres) ; un second appui revient à la page quittée |
| **Share** | [Barre latérale](Barre-laterale), pilotable à la croix |
| Joystick gauche / droit | Souris / défilement |
| L1 / R1 | Volume − / + (en continu si maintenu) |
| L2 / R2 | Titre précédent / suivant |
| L3 / R3 | Clic gauche / droit |

### Pendant un jeu Moonlight

Dès que `moonlight-qt` tourne, le service libère la manette, qui redevient une vraie manette pour le jeu. **PS maintenu** ouvre alors un panneau propre au jeu (éteindre la manette ou quitter le jeu), et la manette revient au jeu à sa fermeture.

### Dans le panneau rapide

Tant que le panneau est ouvert, ✕ envoie `Entrée` et ○ envoie `Échap`. La croix et L1 / R1 gardent leur rôle. Le détail des déplacements est sur la page [Panneau rapide](Panneau-rapide#se-déplacer-dans-le-panneau).
