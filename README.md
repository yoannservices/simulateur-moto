# Simulateur de moto

Version : 1.0.0 (2026-12-25)

Simulateur de moto 3D sur route de col, jouable dans le navigateur. (Ancien nom : Moto Rider, puis Simu Moto.)

**▶ Démo en ligne : [https://yoannservices.github.io/simulateur-moto/](https://yoannservices.github.io/simulateur-moto/)**

## Fonctionnalités

- Choix de la moto, du décor (montagne ou route ouverte), de la lumière et des aides
- Plusieurs caméras : 3e personne, pilote, roue avant
- Puissances et poids proches des valeurs constructeur (arrondies)

## Commandes

| Touche | Action |
|---|---|
| Z / W / ↑ | Gaz |
| S / ↓ | Freins |
| Q / A / ← | Gauche |
| D / → | Droite |
| C | Caméra |
| Clic gauche + glisser | Tourner la caméra |
| R | Remettre sur la route |
| Échap | Menu |

## Lancer en local

Aucune installation : ouvrez `index.html` dans un navigateur, ou servez le dossier `public/web/` :

```bash
npx --yes http-server . -p 5180 -c-1 -o
```

puis http://localhost:5180/loisirs/simulateur-moto/

## Structure

- `index.html`, `style.css`
- `js/main.js` : le simulateur

## À savoir

Le comportement est une simulation simplifiée, pas un modèle de course.

## Technologies

HTML, CSS et JavaScript ; rendu 3D avec [Three.js](https://threejs.org/) r186 (chargé depuis un CDN par `assets/three-compat.js`). Sans étape de build.

---

Fait partie de [Mes Projets](https://yoannservices.github.io/) · [Portfolio](https://yoannservices.github.io/portfolio/) · par [@yoannservices](https://github.com/yoannservices)

## Fiche technique

- **Menus (2026-12-22)** : pause = Continuer, Recommencer, Réglages, Écran titre. Titre = Jouer, Réglages, Quitter (retour à l'index du site, `data-quit` ou `window.quitterJeu()`) ; la moto se choisit après « Jouer ». Règle commune : `Loisirs\prive\REGLES-WEB.md`, « Menus ».
Résumé de ce que fait le code, tenu à jour à chaque modification : le lire suffit pour vérifier une information sans relire tout le jeu.

- **Code** : `js/main.js` (script classique).
- **DA** (2026-12-02, passe 2) : carte routière de col. Accueil = papier ivoire avec courbes de niveau au trait fin et profil altimétrique réel de la route (tracé généré par `dessinerProfil()` depuis `RY`). Titre condensé bleu nuit, accent rouge routier. Choix de la moto = tableau sobre (moto, puissance, poids, vitesse). Seul titre d'écran en plaque bleu nuit. HUD = petits blocs alignés (km, altitude, vitesse, régime). Barre du site visible seulement sur l'accueil (classe `body.accueil`). Polices : Bebas Neue (titres), Source Sans 3 (texte). Fichiers : `index.html`, `style.css`, `js/main.js` (`rendre`, `dessinerCarte`, `dessinerProfil`). Écrans : `__sim.menu('home' | 'choice' | 'settings' | 'keys' | 'pause')`. Passe 1 (affiche 1930, bornes, plaques) remplacée.
- **Motos** : Ducati V4R = `ducati-v4r.glb` (yaw 0), les autres = `yamaha-r1.glb` (yaw π) ; pilote procédural.
- **Caméras (C)** : 0 poursuite (distance 4,6 + vitesse × 1,6, orbite à la souris, retour derrière après 1,5 s) ; 1 vue casque (œil (0 ; 1,28 ; 0,1) du repère moto, horizon à moitié incliné) ; 2 vue pilote (position de la tête, vibrations selon la vitesse et le hors-piste).

## Crédits des modèles 3D

Véhicules réels sous licence CC-BY (Sketchfab) : auteurs et licences dans `assets/models/CREDITS.md`.


## Interface (2026-12-11)
Thème sombre et calme (bloc daté à la fin de `style.css`).
