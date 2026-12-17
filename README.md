# Ready to Rec

Site vitrine de readytorec.com (GitHub Pages) : présentation de la marque, pages des applications et politiques de confidentialité.

## Nextop : versions de test

- `nextop/app/` : version web de Nextop (copie de `www/` du dépôt nextop, produite par `npm run build`), servie sur https://readytorec.com/nextop/app/.
- `.github/workflows/nextop-apk.yml` : à chaque changement de `nextop/app/` sur main, compile un APK Android de test avec Capacitor (`tools/nextop-android/`) et le publie dans la release `nextop-android` : https://github.com/Arnevilys/readytorec/releases/download/nextop-android/nextop.apk
- Pour mettre à jour : dans le dépôt nextop, `npm run build`, puis copier `www/` dans `nextop/app/`, et remettre `<meta name="robots" content="noindex, nofollow">` sous le `<title>` de `nextop/app/index.html`.
- `nextop/test/` : page de test non listée (aucun lien depuis le site, noindex) avec le lien APK et le lien vers la version web. Ne pas ajouter ces deux pages à un sitemap ni à robots.txt (robots.txt est public).

## Design system

Le site suit le design system Ready to Rec (artefact Claude « Ready to Rec ») : couleurs porcelaine et jade dans `assets/style.css`, police Inter hébergée sur le site (`assets/fonts/`, licence OFL), logo `assets/ready-to-rec-logo.svg`, monogramme R2R en favicon (`assets/r2r-monogramme.svg`) et logo animé sur l'accueil (`assets/ready-to-rec-pelage.gif`, remplacé par le logo fixe si l'animation est désactivée sur l'appareil). Les icônes des applications restent celles de chaque application. `nextop/app/` n'utilise pas cette feuille de style.
