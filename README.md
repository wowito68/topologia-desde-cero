# Topología Computacional desde Cero

Curso abierto de topología computacional y análisis topológico de datos: de las nubes de puntos y los complejos simpliciales a la homología persistente y sus aplicaciones en neurociencia.

## Publicación

Cada clase es un Markdown con encabezado de Jekyll. El tema es Just the Docs, el mismo de [Neurocomputación desde Cero](https://wowito68.github.io/neuro-desde-cero/) y [Visión desde Cero](https://wowito68.github.io/vision-desde-cero/). Las fórmulas se escriben entre `$$` y KaTeX las dibuja en el navegador. El flujo `.github/workflows/pages.yml` compila con Jekyll y publica en GitHub Pages en cada push a `main`.

Para activar la publicación la primera vez: `Settings → Pages → Build and deployment → Source: GitHub Actions`.

## Desarrollo local

- `bundle install && bundle exec jekyll serve`
- El código de las clases usa solo Python estándar: `python3` basta para ejecutarlo.
