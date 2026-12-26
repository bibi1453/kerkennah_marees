# Contexte pour GitHub Copilot

Application de marées et de baignade pour les îles Kerkennah (Tunisie). Réponds en français.

## Règles
- Tout tient dans `index.html` (HTML, CSS, JavaScript sans framework). Pas d'étape de compilation.
- Textes de l'interface en français. Heures de Tunisie (UTC+1, sans heure d'été).
- Mobile d'abord (400 px), thèmes clair et sombre via les variables CSS de `:root`.
- Ne modifie que ce qui est demandé ; garde le design existant.

## Repères dans le code
- Modèle de marée : entre `/*MODEL*/` et `/*END-MODEL*/`, constantes dans `K`.
  Ne change pas `K` à la main : recale sur `donnees-calibration.csv`.
- Baignade : `PROFILES` (niveau minimal, courant maximal) et `windows()`.
- Vives-eaux / mortes-eaux : `tideKind()` (>= 1,10 m / <= 0,75 m d'amplitude).
- Météo : `wxFetch()` et `renderWx()`.
- Pages : `showView()` (`#marees`, `#meteo`).
