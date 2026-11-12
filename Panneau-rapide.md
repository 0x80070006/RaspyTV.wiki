# Panneau rapide (PS maintenu)

![Panneau rapide](images/panneau-ps.png)

**Maintenez PS une seconde** sur la manette pour ouvrir le panneau. Il apparaît en fondu au-dessus de tout, avec un voile noir à 50 % sur le reste de l'écran. Il se ferme avec **○**, **PS**, **Échap**, un clic sur le voile ou après 60 s sans action.

## Carte de gauche : lecture et son

### Lecture en cours

Le panneau affiche ce qui joue, en donnant la priorité à **NouTube Music**, même si vous êtes sur l'accueil ou dans une autre application. On y trouve :

- l'application, la jaquette, le titre et l'artiste ;
- la **barre de lecture** : ‹ › reculent ou avancent ;
- **⏮ Précédent**, **⏯ Lecture / pause** et **⏭ Suivant**.

« Précédent » revient d'abord au début du titre s'il joue depuis plus de 3 secondes, comme sur un lecteur classique. Les boutons passent par les commandes du site (Media Session), ce qui les rend fiables même quand le lecteur est masqué.

Quand rien ne joue, la carte le dit et propose de lancer une musique dans NouTube Music.

### Son

- La barre de **volume** se règle avec ‹ ›, par pas de 2 %. Elle affiche « Muet » quand la sortie est coupée.
- **Sortie audio** liste les sorties disponibles : la sortie active est marquée « Active », et un casque Bluetooth jumelé mais éteint affiche « Se connecter ». Valider une sortie bascule le son dessus, y compris pour les lectures en cours.

## Carte de droite : manette et alimentation

- **Manette** : batterie en pourcentage, état de charge, liaison Bluetooth ou USB, et **Éteindre la manette** (en Bluetooth).
- **Alimentation** : ouvre une confirmation.

![Confirmation](images/panneau-ps-alimentation.png)

La confirmation propose **Éteindre le Raspberry Pi**, **Redémarrer** ou **Annuler**. Le focus part toujours sur **Annuler** : un double appui sur ✕ ne peut donc pas éteindre la TV par erreur.

## Se déplacer dans le panneau

| Touche | Action |
| --- | --- |
| ↑ ↓ | Élément précédent ou suivant dans la carte |
| ‹ › | Bouton voisin sur la même ligne (⏮ ⏯ ⏭), sinon l'autre carte |
| ‹ › sur le **volume** ou la **barre de lecture** | Règlent la valeur au lieu de changer de carte |
| ✕ | Valider |
| ○ ou PS | Fermer |

À l'ouverture, le focus se place sur **Lecture / pause** si quelque chose joue, sinon sur la **sortie audio active**, d'où ‹ › mènent directement à la carte de droite.
