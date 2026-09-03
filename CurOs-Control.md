# Futur Cur!Os Control

Cur!Os-MS est volontairement un **prototype joueur + serveur minimal**. Les
fonctions lourdes (dashboard, équipes, rôles, scoring, administration, gestion
de packs) appartiennent au futur **Cur!Os Control**.

## Architecture actuelle

```
Smartphone (navigateur)
  ├─ client/index.html   (ASCII, sans framework)
  ├─ GPS, boussole, mouvement, vibration, caméra QR
  └─ lecteur de pack JSON
        │  même Wi-Fi, HTTP
        ▼
PC / serveur LAN
  └─ server/server.py   (Python stdlib, 0.0.0.0:8787)
       ├─ GET /api/health
       ├─ GET /api/pack
       ├─ GET /api/session
       ├─ GET /api/interfaces
       └─ fichiers statiques client/  (dont /control)
```

Le panneau **`http://localhost:8787/control`** est la porte d'entrée côté PC :
il détecte les interfaces, affiche les adresses et génère les QR (impression /
export JPEG).

## Connexion par QR

`curios://pair?server=http%3A%2F%2FADRESSE%3A8787&session=IDENTIFIANT`

1. Le joueur scanne le QR (caméra / `BarcodeDetector`).
2. Le client enregistre `server` et `session`.
3. Il interroge `/api/health` puis `/api/pack`.
4. Le parcours démarre.

## Interfaces préparées (non implémentées en v0.2.0)

- **Rôles** joueur / animateur,
- **Équipes** et identité des joueurs,
- **Sessions** persistantes et authentifiées (token signé),
- **Packs signés** (intégrité + source fiable),
- **Synchronisation des découvertes**,
- **Mode hors-ligne** (déjà possible : le client garde le pack en cache),
- **Serveur de pilotage sérieux** (multi-utilisateurs, HTTPS, supervision).

## Diffusion attendue (Cur!Os Control)

- Serveur HTTPS, gestion comptes et rôles.
- Dashboard animateur (carte, progression, scores).
- Création et signature de packs (KML/CSV → JSON).
- Sessions multi-joueurs synchronisées en temps réel.
- Administration (invitations, contenus, statuts).

Rien de ceci n'est implémenté dans Cur!Os-MS v0.2.0 : c'est un prototype
fonctionnel, pas une maquette statique.