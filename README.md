# Optimizador de cortes

Optimizador de cortes: carga DXF, nesting en placas estándar, PDF con corte y plegado, DXF del nesting.

Funciona en computadora y celular, y se puede instalar como app (PWA). Después de abrirla una vez con conexión, anda sin internet.

## Archivos

- `index.html`: la página completa, sin dependencias. Todo se calcula en el navegador.
- `manifest.webmanifest`: nombre, colores e íconos de la app instalada.
- `sw.js`: service worker que guarda la app para usarla sin conexión.
- `icons/`: íconos de la app (SVG y PNG).

## Probar en la computadora (terminal)

```
cd optimizador-cortes
python -m http.server 8000
```

Abrir http://localhost:8000. El service worker solo funciona en `localhost` o en `https`, no abriendo el archivo con doble clic.

## Probar en el celular

La forma simple: la página publicada en GitHub Pages (`https`), https://franherradaspiller.github.io/optimizador-cortes/

- Android (Chrome): abrir la página y tocar «Instalar app» arriba a la derecha, o el menú ⋮ → «Instalar app».
- iPhone (Safari): tocar Compartir → «Agregar a inicio».
- Para probar sin conexión: abrirla una vez, poner el teléfono en modo avión y abrir la app desde el ícono.

## Publicar una versión nueva

Al cambiar `index.html` u otro archivo de la app, subir `VERSION` en `sw.js` (por ejemplo `v1` → `v2`) para que los teléfonos con la app instalada bajen la versión nueva.
