# GitHub Pages y GitHub Actions: práctica

Sitio estático de práctica que se publica automáticamente en GitHub Pages con un workflow de GitHub Actions. Repositorio de prueba, sin datos personales.

## Estructura

- `site/index.html` y `site/styles.css`: el sitio.
- `.github/workflows/pages.yml`: el workflow que verifica, empaqueta y publica el sitio.

## Cómo funciona

1. Cada `push` a `main` (o una ejecución manual desde la pestaña Actions) dispara el workflow.
2. El job `build` descarga el código, verifica que exista `site/index.html`, configura Pages y sube la carpeta `site/` como artefacto.
3. El job `deploy` publica ese artefacto en GitHub Pages.

En Settings → Pages, la fuente (Source) está en **GitHub Actions**.

## Uso de IA

Elaborado con ayuda de Claude (IA) y revisado por el estudiante.
