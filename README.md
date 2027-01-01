# Partitura sonora de Barcelona · 1976 · 2026 · 2076

Web interactiva del proyecto de cartografía sonora del Grupo 03 (Teorías Críticas, Elisava).
52 puntos de ruido medidos en Les Corts, l'Eixample, Horta-Guinardó y Gràcia, convertidos en una partitura gráfica.

- `index.html` — la web (partitura 2D, vista 3D por capas, cartografía, fichas y guía). Funciona sin servidor ni conexión.
- `fotos/`, `tiles/`, `lib/` — fotos de las mediciones, cortes del mapa de sonido y motor 3D (three.js r147).
- `material/` — composición final en SVG y PDF, y los datos de los 52 puntos en JSON.

Para publicarla basta con servir la carpeta tal cual (GitHub Pages, Cloudflare Pages o Netlify).

## Publicación

La web está en https://partitura-sonora.pages.dev. Cada cambio en `main` se publica solo con GitHub Actions (`.github/workflows/publicar.yml`).
