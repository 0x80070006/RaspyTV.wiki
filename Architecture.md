# Architecture

RaspyTV repose sur trois processus qui communiquent par des sockets Unix et deux fichiers d'état.

```
                 ┌──────────────────────────── Electron (main.js) ────────────────────────────┐
  manette ──►    │  fenêtre kiosque : accueil + paramètres (index.html, renderer.js)          │
 (TelecomHand)   │  une vue isolée par application : Jellyfin, NouTube, Twitch, Immich…      │
      │          │  Jellyfin · NouTube · Moonlight · audio (pactl) · météo · alimentation     │
      │          └─────▲──────────────────────────────┬───────────────────────────────────────┘
      │                │ raspytv-nav.sock (JSON)      │ raspytv-layer.sock · nav-state.json · panel-state.json
      └────────────────┤                              ▼
                       │          ┌──────────────── layer-nav.py (GTK layer-shell) ─────────────┐
                       └──────────┤  barre latérale · indicateur de volume · panneau rapide · voile │
                                  └──────────────────────────────────────────────────────────────┘
```

## Les fichiers

| Fichier | Rôle |
| --- | --- |
| `main.js` | Processus principal : fenêtre kiosque, vues des applications et leur mise en mémoire, session Jellyfin (accueil, « Continuer »), NouTube, Moonlight, audio PipeWire / PulseAudio, météo, socket de commande, alimentation. Il lance `layer-nav.py` et le relance s'il s'arrête. |
| `preload.js` | Pont `window.raspy` exposé à l'interface, avec isolation de contexte. |
| `index.html`, `renderer.js` | Accueil et paramètres. Navigation spatiale à la croix (`spatialMove`, `settingsMove`), focus restauré après chaque rendu. |
| `style.css`, `layout-override.css` | Styles de l'interface. |
| `tv-input-adapter.js` | Injecté dans les sites : navigation au clavier entre liens et boutons. |
| `layer-nav.py` | GTK 3 + gtk-layer-shell : barre latérale, indicateur de volume, panneau rapide et voile, sur la couche overlay de Wayland, donc au-dessus de tout, Moonlight compris. |
| `noutube-preload.js`, `noutube/` | Script NouTube (AGPL-3.0) et réglages : publicités, Shorts, SponsorBlock. Le préchargement capte aussi les commandes Media Session (suivant / précédent) pour que le panneau les appelle directement. |
| `cookie-import.js` | Import d'une session YouTube au format `cookies.txt`. |
| `nav.*`, `edge.html` | Détection du bord gauche de l'écran. |
| `moonlight-overlay.*`, `overlay-preload.js`, `moonlight-kiosk-setup.py` | Intégration de Moonlight. |
| `gallery.*`, `keyboard.*` | Mode Tableau et clavier virtuel. |
| `raspytv.service`, `start-kiosk.sh`, `labwc-autostart`, `raspy-tv.desktop` | Démarrage et relance. |

## Communication

| Canal | Sens | Contenu |
| --- | --- | --- |
| `raspytv-nav.sock` | vers `main.js` | Commandes JSON (voir [Socket de commande](Socket-de-commande)) |
| `raspytv-layer.sock` | vers `layer-nav.py` | Ouvrir ou fermer le panneau |
| `nav-state.json` | `main.js` → `layer-nav.py` | Page active, applications, volume |
| `panel-state.json` | `main.js` → `layer-nav.py` et autres | Lecture en cours, volume, sorties audio |
| `raspytv-panel.open` | `layer-nav.py` → service manette | Présent tant que le panneau est ouvert |

## Sécurité

- Les sites tournent dans des vues `sandbox` avec `contextIsolation`, sans `nodeIntegration`. Les pop-ups sont bloquées et seule la permission plein écran est accordée.
- Chaque appel IPC vérifie la fenêtre qui l'envoie.
- Les sockets sont locaux, dans le dossier d'exécution de l'utilisateur.
- L'alimentation n'accepte que `reboot` et `poweroff`, passe par `sudo -n` (jamais de mot de passe demandé) et passe toujours par une confirmation dans l'interface.
- Les adresses et sessions sont rangées hors du dépôt, dans `~/.config/raspy-tv/` (droits `600` / `700`).
