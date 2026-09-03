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

Double-clic sur **`Lancer-Serveur.cmd`** : le serveur démarre sur `0.0.0.0:8787`
et ouvre automatiquement le panneau de contrôle dans le navigateur.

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
Cur!Os-MS v0.2.0 — serveur : http://0.0.0.0:8787
  Panneau de contrôle : http://localhost:8787/control
  Adresses réseau détectées :
    Wi-Fi : http://192.168.1.42:8787
```

## Le panneau de contrôle serveur

Ouvre **`http://localhost:8787/control`**. Il affiche côté PC :

- l'état du serveur et sa version,
- chaque **interface réseau détectée** avec son adresse et **2 QR générés à la
  volée** : la fiche mobile (`/`) et le QR de « pairing »
  (`curios://pair?server=...&session=...`),
- les boutons :
  - **[Imprimer / PDF]** : imprime les QR pour les distribuer,
  - **[Export JPEG]** : télécharge une feuille `curios-ms-connexion-*.jpg`,
  - **[Session suivante]** : régénère un identifiant de session.

## Tests

```bash
python -m unittest discover -s tests -v
```

Couvre le serveur (health, pack, session, interfaces, control, statique, 404)
et le format du pack (structures, références missions/notions, coordonnées
réelles).

## Dépannage rapide

| Problème | Cause | Solution |
| --- | --- | --- |
| Le téléphone n'ouvre pas la page | Réseaux différents | Même Wi-Fi ; le panneau affiche la bonne adresse |
| **Windows Firewall** bloque | Règle entrante absente | `New-NetFirewallRule -DisplayName "Cur!Os-MS 8787" -Direction Inbound -Protocol TCP -LocalPort 8787 -Action Allow` |
| GPS/caméra refusés | Contexte non sécurisé | Nécessite HTTPS ; voir [[Capteurs et sécurité]] |
| Caméra indisponible | `BarcodeDetector` absent | Utiliser Chrome/Edge récent |
| Port occupé | Autre service sur 8787 | `--port 8788` (mettre à jour le QR) |