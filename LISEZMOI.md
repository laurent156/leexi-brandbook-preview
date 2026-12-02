# Brandbook Leexi — version web

Une page unique, à partager en interne ou à publier sur le site. Les équipes y trouvent les règles
et, surtout, **les fichiers à télécharger** — ce que le Figma ne permet pas à qui n'y a pas accès.

## Ce qu'il y a dedans

| Section | Contenu |
|---|---|
| Couverture | Reprise de la couverture du brandbook : version et date |
| 01 Fondations | Promesse, positionnement, piliers, cibles, preuves et faits sécurité |
| 02 Voix & ton | Les quatre traits, le ton par canal, les noms de produits, le glossaire |
| 03 Logo | Les trois éléments, les quatre versions, ce qu'il ne faut pas faire, les 12 SVG |
| 04 Couleurs | La palette, la règle vert/violet, l'usage d'Alert |
| 05 Typographie | Inter, l'échelle, un exemple en situation, les règles |
| 06 Univers graphique | Les ondes, les dégradés, les aplats, la répartition dans un deck |
| 07 Composants | Surfaces, boutons, badges, mesures, iconographie — rendus en HTML, pas en images |
| 08 Téléchargements | Les trois lots : logos, fonds, couleurs |

## Le voir

Double-cliquer sur `index.html` ne suffit pas toujours : certains navigateurs bloquent les fichiers
voisins ouverts depuis le disque. Le plus sûr, depuis ce dossier :

```bash
python3 -m http.server 8777
```

puis ouvrir `http://localhost:8777`.

## Le publier

Le dossier est autonome : aucune dépendance, aucun compte, aucun script externe sauf la police Inter
chargée depuis Google Fonts. Il se dépose tel quel sur n'importe quel hébergement statique — Netlify,
Vercel, GitHub Pages, ou un sous-dossier de leexi.ai.

Poids total : environ 310 Ko.

## Les composants sont du vrai HTML

Les cartes, boutons, badges et pastilles de la section 03 ne sont pas des captures : ce sont les
composants eux-mêmes, en HTML et CSS. Un développeur peut ouvrir `styles.css`, prendre la règle
et la poser dans son projet. Les couleurs y sont des variables CSS, nommées comme dans Figma.

## Ce que cette page n'est pas

Elle ne remplace pas le brandbook Figma, qui reste la source. Les chapitres Supports et templates et
Gouvernance n'y figurent pas, ni les planches Slides et LinkedIn — ils s'adressent à l'équipe design
et marketing, pas à toute l'entreprise.

Quand le Figma change, cette page ne change pas toute seule. Il faut la reprendre.
