# Portfolio — Miandrisoa Sehenomanjaka

Portfolio one-page réalisé avec React + Vite, en français et responsive desktop / tablette / mobile.

## Lancer le projet

Prérequis : Node.js 20 ou plus récent.

```bash
npm install
npm run dev
```

Pour générer la version de production :

```bash
npm run build
npm run preview
```

## Structure

- `src/main.jsx` : sections, navigation, interactions et contenu du portfolio.
- `src/style.css` : identité graphique, responsive et animations.
- `public/assets/` : portrait, visuels de projets, chapeau de diplômé et nouvelle illustration de création.

## Personnalisation

Les textes des projets et les formations sont définis au début de `src/main.jsx`. Les images correspondantes se trouvent dans `public/assets/`.

Les animations respectent le réglage système `prefers-reduced-motion`.
