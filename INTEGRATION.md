# Intégrer le brandbook sur leexi.ai

Note à destination de l'équipe technique Leexi. Le dossier est autonome : du HTML, du CSS et des SVG.
Pas de build, pas de dépendance, pas de framework. Il se déploie comme n'importe quel fichier statique.

## Où poser le dossier

**Next.js** — dans `public/brand/`. Le site est alors servi à `leexi.ai/brand/`.
Ne pas le mettre dans `app/` ou `pages/` : Next tenterait d'interpréter `index.html` comme une route
React et le déploiement échouerait. Dans `public/`, les fichiers sont servis tels quels.

**Nuxt** — dans `public/brand/` également (`static/brand/` en Nuxt 2).

**Site statique ou serveur classique** — n'importe quel sous-dossier accessible en HTTP.

**Hébergement dédié** — le dossier se dépose tel quel sur Netlify, Vercel, Cloudflare Pages ou
GitHub Pages, sans commande de build. Un glisser-déposer suffit.

## Les chemins sont relatifs

Toutes les références internes sont relatives (`styles.css`, `assets/logos/leexi-mono-night.svg`).
Le dossier fonctionne donc à la racine d'un domaine comme dans un sous-dossier, sans rien modifier.

Un seul cas demande une retouche : si le dossier est renommé ou éclaté. Tant qu'`index.html`,
`styles.css` et `assets/` restent côte à côte, il n'y a rien à faire.

## La police Inter

Elle est chargée depuis Google Fonts, dans le `<head>` d'`index.html` :

```html
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
```

Si la politique de sécurité du site interdit les domaines externes, cette requête sera bloquée et la
page retombera sur la police système — lisible, mais hors charte. Deux solutions :

1. **Autoriser les domaines** dans la CSP : `fonts.googleapis.com` en `style-src`,
   `fonts.gstatic.com` en `font-src`.
2. **Héberger Inter** (licence SIL Open Font, usage commercial libre) : déposer les fichiers `.woff2`
   dans `assets/`, remplacer le `<link>` par des règles `@font-face`, et retirer les deux
   `<link rel="preconnect">` qui le précèdent.

C'est la seule dépendance externe de la page. Tout le reste est dans le dossier.

## Ce qu'il y a dans le dossier

| Fichier | Rôle |
|---|---|
| `index.html` | La page entière, une seule page |
| `styles.css` | Les styles, avec les couleurs de marque en variables CSS |
| `assets/logos/` | 12 SVG : Leexi, Leexi One et le symbole, en 4 versions |
| `assets/fonds/` | 11 SVG : ondes, dégradés et aplats, plus leur équivalent CSS |
| `assets/couleurs/` | Nuancier SVG, variables CSS et JSON |
| `assets/*.zip` | Les trois lots téléchargeables, liés depuis la page |

Les `.zip` doivent être servis tels quels : ce sont eux que les boutons de téléchargement pointent.
Aucun traitement, aucune optimisation d'image à appliquer sur le dossier `assets/`.

## Les composants sont du vrai code

La section 07 n'est pas une capture d'écran : les cartes, boutons, badges et pastilles sont les
composants eux-mêmes, en HTML et CSS. Les couleurs y sont des variables CSS nommées comme dans Figma
(`--night`, `--green`, `--violet`…). Elles se reprennent directement dans le produit.

## Accessibilité et compatibilité

- Navigation au clavier fonctionnelle, structure sémantique (`aside`, `main`, `section`, titres hiérarchisés).
- Les animations au défilement se désactivent seules si le système demande moins d'animation
  (`prefers-reduced-motion`).
- Responsive à partir de 320 px. La barre latérale passe en bandeau horizontal sous 1100 px.
- Aucun script externe, aucun traceur, aucun cookie.

## Mettre à jour

La source du brandbook est un fichier Figma. Cette page en est une restitution : elle ne se met pas à
jour toute seule. Toute évolution se fait dans Figma, puis est reportée ici à la main.
