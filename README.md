# Marées Kerkennah

Application web en un seul fichier (`index.html`), sans installation ni compilation.

- **Marées** : calculées dans la page (modèle harmonique M2, S2, N2, K2).
- **Météo** : Open-Meteo, sans clé. Gratuit pour un usage non commercial, attribution obligatoire (CC BY 4.0).
- **Soleil, lune, calendrier hégirien** : calculés dans la page.

## Ouvrir

Double-clique sur `index.html`, ou publie le dépôt avec GitHub Pages
(Settings > Pages > Deploy from a branch > `main` / `(root)`).

## Précision

Le modèle est calé sur `donnees-calibration.csv` (septembre 2025, juin, juillet et décembre 2026).
L'écart typique est de 10 à 25 minutes. Ce n'est pas un annuaire officiel : ne pas l'utiliser pour naviguer.
