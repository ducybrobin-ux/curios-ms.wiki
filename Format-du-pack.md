# Format du pack

Les packs sont des fichiers **JSON** stockés dans `pack/`. Le pack par défaut du
dépôt est `pack/curios-ms-ccme.json`.

## Structure

```json
{
  "id": "curios-ms-ccme",
  "name": "Cur!Os-MS — CC & Mé",
  "version": "0.2.0",
  "gpsValidationRadiusMeters": 1.5,
  "pois":     [ ... ],
  "missions": [ ... ],
  "notions":  [ ... ]
}
```

| Champ | Description |
| --- | --- |
| `id` | identifiant unique du pack |
| `name` | nom affiché |
| `version` | version du pack (SemVer) |
| `gpsValidationRadiusMeters` | rayon de validation pédagogique (ici **1,5 m**) |
| `pois` | points d'intérêt (zones GPS) |
| `missions` | épreuves (QCM) |
| `notions` | fiches à débloquer au carnet |

## POI

```json
{
  "id": "CCME-01",
  "name": "Trace 01 - Vidéo Historique",
  "description": "...",
  "lat": 44.9113006,
  "lng": -0.2336759,
  "urls": ["https://youtu.be/..."],
  "radius": 1.5,
  "missions": ["m01", "m02", "m03"]
}
```

| Champ | Description |
| --- | --- |
| `id` | identifiant unique |
| `lat` / `lng` | coordonnées réelles (jamais inventées) |
| `urls` | médias/liens associés |
| `radius` | rayon de découverte (mètres) |
| `missions` | missions possibles sur ce POI (sélection aléatoire) |

## Mission (épreuve)

```json
{
  "id": "m01",
  "subject": "Histoire-géographie",
  "question": "Quelle bonne pratique aide à interpréter un document ?",
  "answers": ["Le contextualiser", "Le recopier", "Ignorer sa source"],
  "correct": 0,
  "notion": "n01"
}
```

- `correct` : index de la bonne réponse dans `answers` (0-based).
- Une bonne réponse libère la notion référencée par `notion`.

## Notion (carnet)

```json
{
  "id": "n01",
  "subject": "Histoire-géographie",
  "title": "Lire un document",
  "text": "Identifier source, contexte, auteur, date et intention avant d'en tirer une conclusion."
}
```

## Données

Le pack `curios-ms-ccme` contient les **14 POI réels** extraits du KML du projet
`CC & Mé` fourni. **Aucune coordonnée n'a été inventée**.

## Contrat de validation

Les tests (`tests/test_pack_format.py`) vérifient :

- métadonnées (id, version, rayon 1,5 m),
- POI présents, structurés, coordonnées réelles et dans l'intervalle,
- identifiants uniques,
- références missions/notions valides,
- épreuves : ≥ 2 réponses, index `correct` dans l'intervalle,
- notions : titre + texte non vides.