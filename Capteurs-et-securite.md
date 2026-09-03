# Capteurs et sécurité

Cur!Os-MS utilise les capteurs du navigateur mobile. Ces APIs imposent des
contraintes variables selon le système et le contexte de navigation.

## Contexte sécurisé (HTTPS)

Ces APIs ne sont disponibles que dans un **contexte sécurisé** :

- `navigator.geolocation`
- `navigator.mediaDevices` et `getUserMedia` (caméra)
- `deviceorientation` (iOS 13+)
- `navigator.vibrate` (parfois restreint hors HTTPS)

Un contexte sécurisé = page servie en `https://`, ou `http://localhost`.
`http://IP_DU_PC:8787` **n'est pas** un contexte sécurisé.

Concrètement : un Android récent autorise GPS et caméra depuis
`http://IP:8787` ; iOS l'exige souvent en HTTPS. Le serveur du prototype LAN
suffit pour Android et pour les tests PC ; une session iOS fiable nécessitera
HTTPS (futur Cur!Os Control).

## APIs utilisées

| API | Source | Autorisation |
| --- | --- | --- |
| `Geolocation.watchPosition` | `navigator.geolocation` | requise à chaque session |
| `deviceorientation` / `deviceorientationabsolute` | fenêtre | iOS : `requestPermission()` |
| `devicemotion` | fenêtre | iOS : `requestPermission()` |
| `navigator.vibrate` | fenêtre | si matériel + contexte |
| `BarcodeDetector` | `window` | Chrome/Edge récents |
| `getUserMedia` | `navigator.mediaDevices` | requise au scanner |

## Boussole

- iOS : `webkitCompassHeading` (vrai nord).
- Android : `alpha` dans `deviceorientationabsolute` (vrai nord).
- Sans permission iOS, le cap reste affiché `---`.
- La demande de permission iOS doit se faire lors d'un geste utilisateur
  (« DÉMARRER »).

## GPS : honnêteté sur la précision

Le pack exige un rayon de **1,5 m**. Le client affiche la précision GPS réelle
(`±X m`) et ne déclenche une découverte que lorsque la position entre dans le
rayon. Il ne prétend jamais que le GPS est précis à 1,5 m si `accuracy` est bien
supérieur.

## QR

Le scan s'appuie sur `BarcodeDetector` si disponible (Chrome, Edge).
Le schéma `curios://pair` est un schéma d'application : le client remplace le
préfixe par `http://`, en extrait `server` et `session`, puis appelle
`/api/health` et `/api/pack`.