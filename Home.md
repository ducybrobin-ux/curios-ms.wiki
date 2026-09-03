# Cur!Os-MS

**Cur!Os-MS** est une application mobile de révision « en marchant », dérivée
légère du moteur **Cur!Os**. Le téléphone devient un instrument de terrain :
GPS pour valider une zone, boussole pour la direction du prochain point,
accéléromètre pour les mouvements, vibration pour les retours discrets et
caméra pour scanner un QR de session.

- Dépôt : `https://github.com/ducybrobin-ux/curios-ms`
- Version courante : **v0.2.0** (SemVer)
- Licence : **AGPL-3.0**

> Ce dépôt est un **prototype joueur + serveur minimal**. Il ne reproduit pas le
> dashboard complet de Cur!Os, le chargement complexe de packs, les équipes, les
> rôles, le scoring ni les fonctions d'administration. Ceux-ci appartiennent au
> futur **Cur!Os Control**.

## Démarrage ultra simple (Windows)

Double-clic sur `Lancer-Serveur.cmd` : le serveur démarre et ouvre le panneau de
contrôle. C'est tout.

En ligne de commande :

```bash
python server/server.py --host 0.0.0.0 --port 8787 --open
```

Ouvre ensuite le panneau **`http://localhost:8787/control`** : il détecte les
interfaces (Wi-Fi, Bluetooth, Ethernet...), affiche les adresses et génère les
**QR à imprimer / exporter en JPEG**.

## Pages

- [[Installation|Installation & lancement]]
- [[Protocole QR|Protocole QR]]
- [[Format du pack|Format du pack]]
- [[Capteurs et sécurité|Capteurs et sécurité]]
- [[Futur Cur!Os Control|Futur Cur!Os Control]]

## Licences tiers

La génération de QR utilise [`qrcode-generator`](https://github.com/kazuhikoarase/qrcode-generator)
(MIT), vendoriée dans `client/vendor/`.