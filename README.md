# APAIT · Grupo I · Inundaciones en el río Trishuli (Nepal)

Detección de cambios por inundación en la cuenca del Trishuli (Nepal) con Google Earth Engine.

## Repositorios

- **GEE (fuente de verdad):** `users/anwei/apait-trishuli`, editado desde el Code Editor.
- **GitHub (entrega):** espejo de GEE. Se actualiza con:

  ```
  git pull origin master
  git push github master:main
  ```

  > En GEE la rama se llama `master` y en GitHub `main`: `master:main` sube el `master` local a la rama `main` de GitHub.

## Estructura

| Carpeta    | Contenido                                     |
|------------|-----------------------------------------------|
| `scripts/` | Scripts `.js` de GEE                          |
| `docs/`    | Memoria, notas y material de apoyo            |
| `figures/` | Figuras exportadas que aparecen en la memoria |

## Scripts → figuras / resultados

| Script | Figura / número que genera |
|--------|----------------------------|
| `scripts/01_aoi_datos` | Zona de estudio (polígono a mano, área en km²) y compuestos PRE/POST de Sentinel-2 (Cloud Score+) y Sentinel-1 (nº de imágenes por periodo) |
