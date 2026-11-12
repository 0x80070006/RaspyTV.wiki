# Socket de commande

RaspyTV écoute sur un socket Unix **local** : `$XDG_RUNTIME_DIR/raspytv-nav.sock`, en général `/run/user/1000/raspytv-nav.sock`. Chaque connexion envoie **un objet JSON**. C'est par là que la barre latérale, le panneau rapide et le service manette TelecomHand pilotent l'interface.

Le socket se trouve dans le dossier d'exécution de l'utilisateur (droits `0700`) : seuls les programmes de cet utilisateur y ont accès, et rien n'est exposé sur le réseau.

## Exemples

```bash
# Python
python3 -c 'import socket,json,os; s=socket.socket(socket.AF_UNIX); s.connect(os.environ["XDG_RUNTIME_DIR"]+"/raspytv-nav.sock"); s.sendall(json.dumps({"action":"media","op":"next"}).encode())'

# socat
echo '{"action":"launch","id":"youtube-music"}' | socat - UNIX-CONNECT:$XDG_RUNTIME_DIR/raspytv-nav.sock
```

## Commandes

### Navigation

| JSON | Effet |
| --- | --- |
| `{"action":"home"}` | Accueil |
| `{"action":"settings"}` | Paramètres |
| `{"action":"launch","id":"jellyfin"}` | Ouvre une application (`jellyfin`, `youtube`, `youtube-music`, `twitch`, `homelab`, `immich` ou l'identifiant d'un raccourci) |
| `{"action":"tv-home"}` | Comme PS bref : accueil, puis retour à la page quittée |
| `{"action":"tv-settings"}` | Comme Options |
| `{"action":"tv-back"}` | Retour |
| `{"action":"tv-play-pause"}` | Lecture / pause de la page affichée |
| `{"action":"tv-context"}` | Comme △ |
| `{"action":"tv-nav-peek"}` | Ouvre ou ferme la barre latérale |
| `{"action":"tv-panel"}` | Ouvre ou ferme le panneau rapide |

### Lecture et son

| JSON | Effet |
| --- | --- |
| `{"action":"media","op":"toggle"}` | Lecture / pause de la musique en cours (NouTube Music en priorité) |
| `{"action":"media","op":"next"}` / `"previous"` | Titre suivant / précédent |
| `{"action":"media","op":"seek","value":95}` | Aller à 1 min 35 |
| `{"action":"volume","delta":5}` | Volume +5 % (de −20 à +20 par commande) |
| `{"action":"volume-set","value":40}` | Volume à 40 % |
| `{"action":"audio-output","id":"…"}` | Change de sortie audio (identifiants listés dans `panel-state.json`) |

### État et système

| JSON | Effet |
| --- | --- |
| `{"action":"tv-state"}` | Écrit l'état dans `~/.config/raspy-tv/panel-state.json` **sans** ouvrir le panneau |
| `{"action":"system-power","op":"reboot"}` | Redémarre le Pi (`"poweroff"` pour éteindre). **Aucune confirmation** : c'est à l'appelant de la demander |
| `{"action":"moonlight"}` | Ouvre Moonlight |
| `{"action":"moonlight-game","name":"…"}` | Lance un jeu par son nom |
| `{"action":"keyboard"}` | Clavier virtuel pendant Moonlight |

## Lire l'état : `panel-state.json`

Après `tv-state`, et en continu tant que le panneau est ouvert, RaspyTV écrit :

```json
{
  "media": { "app": "NouTube Music", "title": "…", "artist": "…", "artwork": "<jaquette mise en cache>",
             "playing": true, "position": 42.1, "duration": 193 },
  "audio": { "volume": 35, "muted": false,
             "outputs": [ { "id": "…", "name": "…", "detail": "…", "kind": "…", "headset": true, "active": true } ],
             "bluetooth": [ … ] }
}
```

`media` vaut `null` quand rien ne joue. Le fichier est remplacé d'un bloc (écriture atomique), donc on ne lit jamais un état à moitié écrit. Panneau ouvert, il est mis à jour chaque seconde.
