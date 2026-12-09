# Arbitrer en Badminton – Voie Professionnelle (PWA)

Outil d'arbitrage UNSS badminton voie pro : feuille de rencontre, relais de score en 12 sets, placement serveur/receveur, export PNG.
By Quentin Delisle.

## Contenu
- `index.html` : l'application
- `manifest.webmanifest` : nom, icônes, couleurs (installation)
- `sw.js` : service worker (fonctionnement hors-ligne)
- `vendor/xlsx.full.min.js` : SheetJS 0.18.5 embarqué (import Opuss hors-ligne)
- `icons/` : icônes de l'application

## Mise en ligne
Déposer le dossier tel quel sur un hébergement HTTPS (GitHub Pages par exemple).
L'installation et le hors-ligne ne fonctionnent pas en ouvrant `index.html` directement depuis le disque.

## Publier une nouvelle version
Incrémenter `VERSION` en haut de `sw.js` (ex. `v1.0.1`). Les appareils affichent alors le bandeau « Mettre à jour ».
