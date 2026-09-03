# Installation & lancement

## Prérequis

**Python 3** sur le PC qui servira d'hôte.

- **Windows** : [python.org](https://www.python.org) (coche « Add Python to PATH »)
  ou `winget install Python.Python`.
- **Linux** : `sudo apt install python3`.
- **macOS** : `brew install python@3`.

Aucune autre dépendance : le serveur n'utilise que la bibliothèque standard.
La lib de QR (`qrcode-generator`, MIT) est **vendoriée** dans `client/vendor/`,
aucun `pip install` n'est nécessaire.

## Récupération

```bash
git clone https://github.com/ducybrobin-ux/curios-ms.git
cd curios-ms
```

## Lancement

### Le plus simple (Windows)

Double-clic sur **`Lancer-Serveur.cmd`** : le script détecte Python, **ouvre
automatiquement le pare-feu** (port 8787, demande UAC si nécessaire), vérifie
le Wi-Fi et démarre le serveur + ouvre le panneau de contrôle.

### En ligne de commande (toutes plates-formes)

```bash
python server/server.py --host 0.0.0.0 --port 8787
```

Ajoute `--open` pour ouvrir automatiquement le panneau :

```bash
python server/server.py --open
```

La sortie détecte automatiquement les interfaces réseau (Wi-Fi, Bluetooth,
Ethernet, ...) :

```
Cur!Os-MS v0.3.0 — serveur : http://0.0.0.0:8787
  Panneau de contrôle : http://localhost:8787/control
  Adresses réseau détectées :
    Wi-Fi : http://192.168.1.42:8787
  SSID : MonReseauWiFi
```

## Le panneau de contrôle serveur

Ouvre **`http://localhost:8787/control`**. Il affiche exactement **2 QR** :

1. **QR Wi-Fi** — le SSID est détecté automatiquement (`/api/wifi`) ; saisir
   le mot de passe (optionnel) génère le QR réseau.
2. **QR jeu** — l'adresse du serveur (`http://IP:8787`).

Boutons :
- **[Imprimer / PDF]** : imprime les 2 QR,
- **[Export JPEG]** : télécharge `curios-ms-qr.jpg` prête à imprimer.

## Tests

```bash
python -m unittest discover -s tests -v
```

Couvre le serveur (health, pack, session, interfaces, wifi, control, statique,
404) et le format du pack (structures, références missions/notions, coordonnées
réelles).

## Dépannage rapide

| Problème | Cause | Solution |
| --- | --- | --- |
| Le téléphone n'ouvre pas la page | Réseaux différents / pare-feu | Même Wi-Fi ; autoriser le port 8787 (admin) : `netsh advfirewall firewall add rule name="CurOsMS 8787" dir=in action=allow protocol=TCP localport=8787` — fait auto par `Lancer-Serveur.cmd` |
| GPS/caméra refusés | Contexte non sécurisé | Nécessite HTTPS ; voir [[Capteurs et sécurité]] |
| Caméra indisponible | `BarcodeDetector` absent | Utiliser Chrome/Edge récent |
| Port occupé | Autre service sur 8787 | `--port 8788` (mettre à jour le QR) |