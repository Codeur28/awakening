# Awakening — Système d'Évolution

Application de progression façon RPG : quêtes quotidiennes, entraînement réel converti en points d'attributs, grimoire de pratiques énergétiques (qi gong, yoga, tummo, méditation), combats et capacités à débloquer.

**En ligne : https://codeur28.github.io/awakening/**

Application web installable (PWA), qui fonctionne hors ligne. Toutes les données restent sur l'appareil (`localStorage`). L'onglet Progression permet d'exporter et d'importer une sauvegarde.

## Fichiers
- `index.html` — toute l'application (HTML, CSS, JS)
- `manifest.webmanifest`, `icon.svg`, `icon-192.png`, `icon-512.png` — installation
- `sw.js` — cache hors ligne. **Incrémenter `CACHE` (`awakening-vN`) après chaque modification** pour que les appareils reçoivent la mise à jour.

## Lancer en local
```
python -m http.server 8770
```
puis ouvrir http://localhost:8770

## Installer
- **Android (Chrome)** : menu ⋮ → « Installer l'application »
- **iPhone (Safari)** : bouton Partager → « Sur l'écran d'accueil »
- **PC (Chrome / Edge)** : icône d'installation dans la barre d'adresse

L'installation sur téléphone nécessite que l'application soit en ligne en https (par exemple GitHub Pages).
