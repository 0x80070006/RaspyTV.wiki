# Configuration

RaspyTV sépare le **code**, qui vient du dépôt, de **votre installation** : adresses, réglages et sessions. Tout ce qui vous est propre est rangé dans `~/.config/raspy-tv/` et n'est jamais publié.

## `site.json` : vos serveurs et votre ville

`install.sh` crée `~/.config/raspy-tv/site.json` (droits `600`). Modifiez-le, puis relancez RaspyTV avec `systemctl --user restart raspytv`.

```json
{
  "jellyfinUrl": "http://192.168.1.20:8096",
  "moonlightHost": "192.168.1.30",
  "dashboardUrl": "http://192.168.1.40:8080/",
  "immichUrl": "https://photos.exemple.fr/",
  "weatherLatitude": 48.8566,
  "weatherLongitude": 2.3522,
  "weatherLabel": "Paris",
  "timezone": "Europe/Paris"
}
```

| Clé | Utilisée pour | Si vide |
| --- | --- | --- |
| `jellyfinUrl` | Tuile Jellyfin, bandeau, « Continuer », « Récemment ajoutés », lecture | `http://jellyfin.local:8096` |
| `jellyfinExtraHosts` | Autres noms du même serveur Jellyfin (par exemple Tailscale), pour garder la session | Aucun |
| `moonlightHost` | Rangée « Jeux » et lancement de Moonlight | Pas de jeux |
| `dashboardUrl` | Tuile « Dashboard » | Tuile masquée |
| `immichUrl` | Tuile « Immich » (photos) | Tuile masquée |
| `weatherLatitude`, `weatherLongitude` | Météo affichée en haut à droite ([Open-Meteo](https://open-meteo.com), sans clé) | Paris |
| `weatherLabel` | Nom de la ville affiché avec la météo | Aucun nom |
| `timezone` | Fuseau de l'horloge, de la météo et du tirage quotidien du bandeau | `Europe/Paris` |

> Un fichier `site.json` invalide est ignoré : RaspyTV reprend alors les valeurs par défaut. Vérifiez la syntaxe avec `python3 -m json.tool ~/.config/raspy-tv/site.json`.

## Jellyfin

Ouvrez la tuile Jellyfin et connectez-vous une fois. RaspyTV garde la session pour remplir l'accueil, chiffrée avec `safeStorage` quand un trousseau est disponible (`jellyfin-session.bin`).

## NouTube (YouTube)

Google refuse souvent la connexion dans un navigateur intégré. RaspyTV peut donc reprendre une session YouTube exportée depuis votre navigateur habituel :

1. Exportez les cookies de youtube.com au format `cookies.txt` (« Netscape ») avec une extension de votre navigateur.
2. Copiez le fichier sur le Pi sous le nom `~/.config/raspy-tv/import/youtube-cookies.txt`.
3. Relancez RaspyTV. Le fichier est importé au démarrage, puis **effacé**.

Seuls les cookies YouTube et Google sont retenus (`cookie-import.js`). Ce fichier donne accès à votre compte : ne le laissez pas traîner ailleurs.

Les réglages NouTube (publicités bloquées, Shorts masqués, SponsorBlock) se trouvent dans `NOUTUBE_SETTINGS`, en haut de `main.js`.

## Le reste de `~/.config/raspy-tv/`

| Fichier | Contenu |
| --- | --- |
| `config.json` | Réglages choisis dans [Paramètres](Parametres), ordre des tuiles, raccourcis |
| `icons/` | Icônes des raccourcis personnalisés |
| `daily-hero.json` | Films tirés au sort pour le bandeau du jour |
| `weather.json` | Dernière météo, réutilisée hors ligne |
| `panel-state.json` | État du [panneau rapide](Panneau-rapide) (lecture, volume, sorties) |
| `logs/raspy-tv.log` | Journal |
