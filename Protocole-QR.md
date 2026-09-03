# Protocole QR

## Format du QR de connexion

Le smartphone ne dépend plus d'un serveur lancé sur le téléphone : le serveur
Cur!Os-MS tourne sur un PC du même Wi-Fi, et le joueur scanne un QR pour se
connecter.

Le QR encode une URL de type :

```
curios://pair?server=http%3A%2F%2FADRESSE_DU_SERVEUR%3A8787&session=IDENTIFIANT
```

Champs :

| Champ | Rôle |
| --- | --- |
| `server` | URL du serveur (ici `http://ADRESSE:8787`), **URL-encodée** |
| `session` | Identifiant de session (ex. `DEMO`, ou un identifiant généré par `/api/session`) |

## Ce que fait le client

1. Le joueur scanne le QR (caméra, `BarcodeDetector`).
2. Le client remplace le préfixe `curios://` par `http://` et extrait `server`
   et `session`.
3. Il contacte `/api/health`, puis `/api/pack`.
4. Le parcours démarre.

## Où obtenir les QR

Tout est généré à la volée dans le **panneau serveur `http://localhost:8787/control`**
(lib `qrcode-generator`, MIT, vendoriée) :

- un QR **fiche mobile** pour chaque interface détectée (`/`),
- un QR **pairing** (`curios://pair?server=...&session=...`),
- boutons **Imprimer / PDF** et **Export JPEG**.

Un QR d'exemple statique est aussi fourni dans `qr/pair-lan-example.png`
(démonstration).

## Le script mobile (`client/index.html`)

```js
// /api/session  -> {"session": "...", "pack": "curios-ms-ccme"}
// /api/pack     -> le pack JSON complet
```

## Sécurité & évolution

Le QR actuel est une **aide au prototype** : il transporte des informations
non signées. Un vrai dispositif de session signé (token + authentification)
arrivera avec **Cur!Os Control**.