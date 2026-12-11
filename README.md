# Pesk Ebrel — suivi satellite

Carte de la position du voilier **Pesk Ebrel** (MMSI `227314800`), mise à jour à partir des positions satellite quotidiennes.

**➡️ [Carte](https://natim.github.io/pesk_ebrel_map/)**

La carte est une page statique : Leaflet, tuiles OpenStreetMap / OpenSeaMap, CSV lu par le navigateur. Même principe que [france-ga-pilot-maps](https://github.com/Natim/france-ga-pilot-maps) pour les prix : **éditer le CSV suffit**, GitHub Pages le sert tel quel.

## Mettre à jour la position

Chaque relevé satellite est une ligne dans [`docs/positions.csv`](docs/positions.csv) :

```csv
observed_at,latitude,longitude,speed_kn,course_deg,alarms,note
2026-09-17T09:31:44Z,36°16'43.05 N,17°35'49.68 W,6.48,174,,
```

| Colonne | Contenu |
| --- | --- |
| `observed_at` | Horodatage UTC (`2026-09-17T09:31:44Z` ou `2026-09-17 09:31:44 UTC`) |
| `latitude` / `longitude` | Degrés décimaux (`36.278625`) ou DMS (`36°16'43.05 N`, `17°35'49.68 W`) |
| `speed_kn` | Vitesse en nœuds, facultative |
| `course_deg` | Cap vrai 0–360°, facultatif |
| `alarms` | Texte d'alarme, vide = aucun |
| `note` | Commentaire libre |

Pour coller les secondes avec le symbole `"` (`36°16'43.05" N`), entourez le champ de guillemets CSV.

Ajoutez la ligne, ouvrez une pull request ou poussez sur `main`. La CI lance `python3 validate_positions.py docs/positions.csv`. Une fois mergée, GitHub Pages republie la carte **sans régénération**.

### Konectis (automatique)

La balise publique [Konectis](https://www.konectis.com/embed/12684aeeab22233e7323c2b0f5197001) publie la dernière position GPS (~3 relevés par jour). Le workflow [Refresh Konectis GPS](.github/workflows/refresh-konectis.yml) est planifié **à :07, :22, :37 et :52 UTC** (quatre fois par heure, jamais à :00). GitHub retarde ou abandonne souvent un cron horaire unique ; ces quatre créneaux augmentent les chances qu’au moins un tour parte. Il lit le JSON `dataPreload`, ajoute une ligne dans le CSV si l’horodatage est plus récent, puis pousse sur `main`. Un relevé plus ancien que la dernière ligne (par exemple quand une trace GPX importée va au-delà) est inséré à sa place chronologique ; un horodatage déjà présent est ignoré.

```bash
python3 fetch_konectis.py --csv docs/positions.csv
```

Au mouillage, une nouvelle ligne Konectis n’est ajoutée qu’une fois (après le dernier point AIS ou GPS déjà proche). Les relevés suivants au même endroit **mettent à jour** ce pin Konectis (horodatage et cap), sans empiler une ligne par passage du cron.

Pour que le bot puisse pousser : **Settings → Actions → General → Workflow permissions → Read and write**.

Les commits poussés par Actions avec `GITHUB_TOKEN` ne déclenchent pas le workflow CI. Quand le CSV change, ce job déploie donc GitHub Pages lui-même (comme le job `deploy` de la CI).

### MarineTraffic (manuel)

MarineTraffic verrouille la lat/lon dans l'interface et sert une page Cloudflare aux fetch HTTP (GitHub Actions compris). On ne simule pas de session navigateur pour contourner ça. Coller le relevé dans le CSV, ou enregistrer la page HTML depuis *votre* navigateur puis :

```bash
python3 fetch_ais.py --html page.html --csv docs/positions.csv
```

Prévisualisation locale :

```bash
python3 -m http.server --directory docs 8000
```

Puis [http://127.0.0.1:8000/](http://127.0.0.1:8000/). `file://` bloque le `fetch()` du CSV.

## Déploiement

GitHub Pages, dossier `docs/`, workflow Actions. **Settings → Pages → Source : GitHub Actions**.

## Licence

MIT, voir [LICENSE](LICENSE).
