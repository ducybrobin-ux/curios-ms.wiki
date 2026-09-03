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
       ├─ GET /api/wifi
       └─ fichiers statiques client/  (dont /control)
```

Le panneau **`http://localhost:8787/control`** est la porte d'entrée côté PC :
il détecte les interfaces, le SSID Wi-Fi, affiche les adresses et génère les
2 QR (Wi-Fi + jeu), avec impression / export JPEG.

## Connexion par QR

Le panneau présente 2 QR :

1. **QR Wi-Fi** : le SSID est détecté automatiquement (`/api/wifi`) ; saisir
   le mot de passe génère un QR de connexion Wi-Fi.
2. **QR jeu** : l'adresse `http://IP:8787` — le téléphone ouvre l'app une fois
   connecté au Wi-Fi.

Le client extrait l'adresse, contacte `/api/health`, puis `/api/pack`.

## Interfaces préparées (non implémentées en v0.3.0)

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

Rien de ceci n'est implémenté dans Cur!Os-MS v0.3.0 : c'est un prototype
fonctionnel, pas une maquette statique.