# Suivi BPF – VoltXpert

Application de suivi de l'activité de formation (bilan pédagogique et financier calqué sur le CERFA 10443*17) pour organismes de formation et formateurs indépendants.

## Application iPhone (PWA — sans Mac, sans App Store)

L'application dans `docs/` est une **Progressive Web App** : elle s'installe sur l'écran d'accueil d'un iPhone depuis Safari, sans ordinateur et sans publication App Store.

### Installation sur iPhone

1. Ouvrir l'adresse de l'application dans **Safari** (site GitHub Pages du dépôt, une fois Pages activé)
2. Toucher le bouton **Partager**, puis **« Sur l'écran d'accueil »** → **Ajouter**
3. L'application se lance ensuite en plein écran, avec son icône, comme une app native

### Contenu

- `docs/index.html` : application complète et autonome (code d'origine + balises PWA)
- `docs/manifest.webmanifest`, `docs/sw.js`, `docs/icons/` : installation sur l'écran d'accueil et fonctionnement hors ligne
- Les données restent stockées **localement sur l'appareil** : exporter régulièrement une sauvegarde JSON (onglet Paramètres)

### Limites connues

- Pas de publication sur l'App Store (usage personnel via Safari)
- L'impression du bilan (`window.print()`) n'est pas supportée par Safari sur iPhone : utiliser les exports CSV ou JSON
- iOS peut vider le stockage des applications web peu utilisées : faire des sauvegardes JSON régulières

## Version navigateur (version d'origine)

Ouvrir `voltxpert-suivi-bpf.html` dans un navigateur récent. Aucune installation ni serveur requis.

- Saisies : sous-traitance, formations en direct, formations confiées à un formateur indépendant
- Bilan annuel par exercice (cadres A, B, E, F-1, F-2, F-3, F-4, G, H) avec contrôles de cohérence
- Stockage local dans le navigateur, export/restauration de sauvegarde JSON, export CSV, impression du bilan
