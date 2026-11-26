# ALEF Technologies, site vitrine

Site statique : aucune installation, aucun build. Les fichiers sont prêts à être publiés.

## Contenu
- `index.html` : le site complet (HTML, CSS et JavaScript dans un seul fichier)
- `robots.txt` et `sitemap.xml` : SEO (remplacer `VOTRE-DOMAINE.com` par votre vrai domaine)
- `.nojekyll` : évite le traitement Jekyll de GitHub Pages

## Publier sur GitHub Pages
1. Créez un dépôt sur GitHub (par exemple `alef-technologies`).
2. Cliquez sur **Add file > Upload files**, glissez les 4 fichiers (dont `.nojekyll`), puis **Commit changes**.
3. Allez dans **Settings > Pages**, choisissez **Deploy from a branch**, branche `main`, dossier `/ (root)`, puis **Save**.
4. Le site apparaît après 1 à 2 minutes à l'adresse `https://VOTRE-COMPTE.github.io/alef-technologies/`.

## À modifier avant la mise en ligne
- Adresse e-mail du formulaire : cherchez `contact@alef-technologies.com` dans `index.html` (3 occurrences) et remplacez-la par l'adresse réelle.
- Nom de domaine : `robots.txt` et `sitemap.xml`. Ajoutez aussi dans `<head>` : `<link rel="canonical" href="https://VOTRE-DOMAINE.com/">` et `<meta property="og:url" content="https://VOTRE-DOMAINE.com/">`.
- Image de partage : ajoutez `<meta property="og:image" content="https://VOTRE-DOMAINE.com/og.jpg">` (1200 x 630 px).
- Note : `robots.txt` et `sitemap.xml` ne sont pris en compte par Google qu'à la racine d'un domaine (dépôt `VOTRE-COMPTE.github.io` ou domaine personnalisé dans Settings > Pages).
