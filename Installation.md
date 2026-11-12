# Installation

## Matériel et système

- Raspberry Pi 4 (2 Go de RAM au minimum ; 4 Go conseillés).
- Raspberry Pi OS **Bookworm**, session graphique **labwc** (Wayland), celle installée par défaut.
- Une TV en HDMI. La manette PS4 est facultative.

## 1. Récupérer RaspyTV

```bash
sudo apt install nodejs npm git
git clone https://github.com/0x80070006/RaspyTV.git ~/MediaHub
cd ~/MediaHub
./install.sh
```

`install.sh` effectue ces étapes :

| Étape | Détail |
| --- | --- |
| Paquets système | `python3-gi`, `gir1.2-gtk-3.0`, `gir1.2-gtklayershell-0.1` (barre latérale et panneau), `pulseaudio-utils` (`pactl`), `bluez`, `playerctl`, `swaybg`, `kanshi`, `grim` |
| Electron | `npm install` dans le dossier du dépôt |
| Service | `~/.config/systemd/user/raspytv.service`, avec le chemin du dépôt |
| Autostart | `~/.config/autostart/raspy-tv.desktop` |
| Configuration | `~/.config/raspy-tv/site.json`, copié depuis `site.example.json` (voir [Configuration](Configuration)) |

## 2. Démarrer automatiquement

Pour une TV dédiée, le plus simple est de laisser labwc lancer RaspyTV à la place du bureau :

```bash
mkdir -p ~/.config/labwc
cp ~/MediaHub/labwc-autostart ~/.config/labwc/autostart
```

Au démarrage, `labwc-autostart` effectue trois actions :

1. il affiche l'image de démarrage (`swaybg`) ;
2. il démarre le service `raspytv` ;
3. si le service échoue, il se rabat sur `start-kiosk.sh`, qui relance l'interface après un plantage.

Le service est relancé quelle que soit la cause de l'arrêt (`Restart=always`) : la TV ne reste jamais sans interface.

## 3. Commandes utiles

```bash
systemctl --user status raspytv        # état
systemctl --user restart raspytv       # relancer après une modification
tail -f ~/.config/raspy-tv/logs/raspy-tv.log
```

## 4. Autoriser Redémarrer / Éteindre

Les boutons d'alimentation lancent `sudo -n systemctl reboot` ou `poweroff`. L'option `-n` n'attend jamais de mot de passe : sans règle sudo, RaspyTV affiche « Droits administrateur requis pour cette action. »

Créez la règle avec `sudo visudo -f /etc/sudoers.d/raspytv` :

```
votre_utilisateur ALL=(root) NOPASSWD: /usr/bin/systemctl reboot, /usr/bin/systemctl poweroff
```

## 5. Options

- **Jeux** : installer `moonlight-qt`, appairer le PC une fois (`moonlight-qt pair <adresse>`), puis renseigner `moonlightHost`. `moonlight-kiosk-setup.py` règle Moonlight en fenêtre sans bordure pour le kiosque.
- **Manette PS4** : voir [Manette](Manette).
- **Arrière-plans vidéo et Mode Tableau** : aucun média n'est fourni. Déposez des MP4 silencieux (720p / 24 i/s conseillés) dans `assets/backgrounds/` et des images dans `assets/art/`, puis listez-les dans `renderer.js` et `gallery.js`.

## Mettre à jour

```bash
cd ~/MediaHub
git pull
npm install
systemctl --user restart raspytv
```

Vos réglages (`~/.config/raspy-tv/`) ne sont pas touchés.
