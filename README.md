# Suivi BPF – VoltXpert

Application de suivi de l'activité de formation (bilan pédagogique et financier calqué sur le CERFA 10443*17) pour organismes de formation et formateurs indépendants.

## Application web (version d'origine)

Ouvrir `voltxpert-suivi-bpf.html` dans un navigateur récent. Aucune installation ni serveur requis.

- Saisies : sous-traitance, formations en direct, formations confiées à un formateur indépendant
- Bilan annuel par exercice (cadres A, B, E, F-1, F-2, F-3, F-4, G, H) avec contrôles de cohérence
- Stockage local dans le navigateur, export/restauration de sauvegarde JSON, export CSV, impression du bilan

## Application iOS (Capacitor)

Le projet Capacitor empaquette `www/index.html` (copie adaptée de l'application web) dans une application iOS native.

### Adaptations iOS

- **Stockage** : Capacitor Preferences (persistant) via le pont natif, avec repli sur `localStorage` hors iOS
- **Exports CSV / JSON** : écriture dans les Documents de l'app via Capacitor Filesystem, puis ouverture de la feuille de partage iOS (Capacitor Share)
- **Bilan** : le bouton devient « Partager le bilan » et génère un fichier HTML autonome (styles inclus), imprimable depuis l'app Fichiers
- Aucune permission spéciale requise (pas de caméra, localisation, etc.)

### Compilation (macOS + Xcode requis)

Prérequis : Node.js, Xcode, CocoaPods.

```bash
npm install
npx cap add ios
npx cap sync ios
npx cap open ios
```

Dans Xcode : sélectionner l'équipe de signature, exécuter sur iPhone, ou Product > Archive pour publier sur l'App Store (programme développeur Apple payant requis).

### Points à valider sur appareil

- Import d'une sauvegarde JSON (sélecteur de fichiers natif)
- Partage des exports CSV/JSON et du bilan
- Persistance des données entre les lancements
