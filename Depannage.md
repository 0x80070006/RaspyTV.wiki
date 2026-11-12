# Dépannage

Commencez toujours par le journal :

```bash
tail -n 50 ~/.config/raspy-tv/logs/raspy-tv.log
systemctl --user status raspytv
```

## L'écran reste noir ou sur l'image de démarrage

- `systemctl --user status raspytv` indique pourquoi le service ne tourne pas.
- Le service attend la session Wayland. Lancé hors session (en SSH par exemple), il s'arrête aussitôt : c'est voulu.
- Après 10 échecs en 2 minutes, systemd abandonne. Corrigez l'erreur, puis lancez `systemctl --user reset-failed raspytv && systemctl --user start raspytv`.

## La barre latérale ou le panneau n'apparaissent pas

La barre et le panneau viennent de `layer-nav.py`. Vérifiez les paquets `python3-gi`, `gir1.2-gtk-3.0` et `gir1.2-gtklayershell-0.1`, puis cherchez `layer nav:` dans le journal. RaspyTV relance `layer-nav.py` 1,5 s après un arrêt.

## La barre latérale reste ouverte

Elle se replie 6 s après le dernier mouvement de souris. Si elle reste ouverte, quelque chose bouge encore le pointeur sur le bord gauche (souris posée de travers, joystick de la manette mal centré).

## « Droits administrateur requis » en voulant éteindre

La règle sudo manque. Voir [Installation](Installation#4-autoriser-redémarrer--éteindre).

## L'accueil n'affiche rien de Jellyfin

- Vérifiez `jellyfinUrl` dans `~/.config/raspy-tv/site.json`, puis relancez RaspyTV.
- Ouvrez la tuile Jellyfin et connectez-vous : l'accueil réutilise cette session.
- Si Jellyfin répond aussi sous un autre nom (Tailscale par exemple), ajoutez ce nom dans `"jellyfinExtraHosts": ["nom.exemple"]`.

## Précédent / suivant ne change pas de titre

Le journal indique la méthode utilisée : `media next: handler` (commande du site), `button` (clic sur le bouton du lecteur) ou `introuvable`. Avec `introuvable`, aucun lecteur n'a été trouvé : lancez la lecture dans NouTube Music.

## Le son sort au mauvais endroit

Le **panneau rapide** ou **Paramètres → Son** choisissent la sortie. Un casque Bluetooth doit être jumelé (`bluetoothctl pair`) puis allumé pour apparaître, et **Actualiser les appareils** relit la liste.

## La manette ne répond pas

- `sudo systemctl status telecomhand-gamepad`
- Batterie : `cat /sys/class/power_supply/ps-controller-battery-*/capacity`. À 5 %, la liaison Bluetooth ne tient plus.
- Le détail est dans le [README de TelecomHand pour Raspberry Pi](https://github.com/0x80070006/TelecomHand).
