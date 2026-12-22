# Ready to Rec

Site vitrine de readytorec.com (GitHub Pages) : présentation de la marque, pages des applications et politiques de confidentialité.

## NexTop : versions de test

- `nextop/app/` : version web de NexTop (copie de `www/` du dépôt nextop, produite par `npm run build`), servie sur https://readytorec.com/nextop/app/.
- `.github/workflows/nextop-apk.yml` : à chaque changement de `nextop/app/` sur main, compile un APK Android de test avec Capacitor (`tools/nextop-android/`) et le publie dans la release `nextop-android` : https://github.com/Arnevilys/readytorec/releases/download/nextop-android/nextop.apk
- Pour mettre à jour : dans le dépôt nextop, `npm run build`, puis copier `www/` dans `nextop/app/`, et remettre `<meta name="robots" content="noindex, nofollow">` sous le `<title>` de `nextop/app/index.html`.
- `nextop/test/` : page de test non listée (aucun lien depuis le site, noindex) avec le lien APK et le lien vers la version web. Ne pas ajouter ces deux pages à un sitemap ni à robots.txt (robots.txt est public).

## Design system

Le site suit le design system Ready to Rec (artefact Claude « Ready to Rec ») : couleurs porcelaine et jade dans `assets/style.css`, police Inter hébergée sur le site (`assets/fonts/`, licence OFL), logo `assets/ready-to-rec-logo.svg`, monogramme R2R en favicon (`assets/r2r-monogramme.svg`) et logo animé sur l'accueil (`assets/ready-to-rec-pelage.gif`, remplacé par le logo fixe si l'animation est désactivée sur l'appareil). Les icônes des applications restent celles de chaque application. `nextop/app/` n'utilise pas cette feuille de style.

## Captures d'écran

`assets/captures/` : captures des applications en WebP, 560 px de large (`nextop-<langue>-<écran>.webp`, `tireves-<écran>.webp`). Celles de NexTop viennent de `nextop/app/`, mascotte masquée, dans chaque langue. Celles de Tirêves viennent des images préparées pour Google Play. Le choix du style sur la page NexTop fonctionne sans JavaScript (boutons radio).

## Langues

Le site existe en français (racine), en anglais (`en/`) et en espagnol (`es/`). Seules les pages des applications proposées dans une langue sont traduites : NexTop (FR, EN, ES) a sa page et sa politique de confidentialité dans les trois langues, Tirêves (FR seulement) n'a que ses pages françaises. Chaque carte et chaque page d'app indique ses langues. Les pages EN/ES ont été générées avec un script ; pour une modification, éditer directement les fichiers HTML des trois langues.
