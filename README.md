# APAIT · Grupo I · Inundaciones en el río Trishuli (Nepal)

Detección de cambios por inundación en la cuenca del Trishuli (Nepal) con Google Earth Engine.

## Repositorios

- **GEE (fuente de verdad):** `users/anwei/apait-trishuli`, editado desde el Code Editor.
- **GitHub (entrega):** espejo de GEE. Se actualiza con `git pull origin master` y `git push github master`.

## Estructura

| Carpeta    | Contenido                                   |
|------------|---------------------------------------------|
| `scripts/` | Scripts `.js` de GEE                        |
| `docs/`    | Memoria, notas y material de apoyo          |
| `figures/` | Figuras exportadas que aparecen en la memoria |

## Scripts → figuras / resultados

| Script | Figura / número que genera |
|--------|----------------------------|
| `scripts/01_aoi_datos` | Zona de estudio (polígono a mano) y compuestos PRE/POST de Sentinel-2 (Cloud Score+) y Sentinel-1 |
