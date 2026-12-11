# APAIT · Grupo I · Colapso glaciar del Langtang Lirung y crecida del Trishuli (Nepal)

Cartografía del área afectada por el colapso glaciar del 26 de agosto de 2026 en la ladera norte del Langtang Lirung (flujo por el Lhende Khola, Bhote Koshi y Trishuli, de Timure a Bidur), combinando cambio óptico (Sentinel-2) y radar (Sentinel-1) en Google Earth Engine.

## Repositorios

- **GEE:** `users/anwei/apait-trishuli`, editado desde el Code Editor.
- **GitHub (entrega):** espejo de GEE. Se actualiza con:

  ```
  git pull origin master
  git push github master:main
  ```

  > En GEE la rama se llama `master` y en GitHub `main`: `master:main` sube el `master` local a la rama `main` de GitHub.

## Estructura

| Carpeta    | Contenido                                                                  |
|------------|----------------------------------------------------------------------------|
| `scripts/` | Scripts de GEE                                                             |
| `docs/`    | Tablas CSV exportadas (`superficie_afectada.csv`, `matriz_confusion.csv`) |

## Scripts → figuras / números

| Script | Qué genera |
|--------|------------|
| `scripts/01_aoi_datos` | Zona de estudio (polígono y área en km²); nº de imágenes S1 por órbita y S2 por periodo; compuestos S2 PRE/POST sin nubes (Cloud Score+) y capas de nº de observaciones válidas |
| `scripts/02_optico_cambio` | dNDVI, dBrillo, umbrales de Otsu y área de cambio óptico |
| `scripts/03_radar_s1` | Cambio VV POST − PRE por órbita (ASC 85, DESC 19), histogramas, umbral de Otsu vs 3 dB, ha por órbita y de la unión |
| `scripts/04_fusion` | Unión óptico OR radar, limpieza ≥ 10 píxeles y clases por sensor |
| `scripts/05_superficie` | Superficie afectada final (ha, km², % de la zona), ha por clase y mapa final con leyenda |
| `scripts/06_validacion` | Matriz de confusión con puntos fotointerpretados sobre S2, exactitud global, kappa, exactitud de productor y usuario, aciertos por sensor y mapa de aciertos/fallos |

## Orden de ejecución

Cada script lee los assets que exporta el anterior. Para reproducir todo desde cero, ejecutar en orden y lanzar sus tareas (pestaña **Tasks**) antes de pasar al siguiente:

1. `01_aoi_datos` → tareas `aoi`, `s2_pre`, `s2_post`
2. `02_optico_cambio` → tarea `cambio_optico`
3. `03_radar_s1` → tarea `cambio_radar`
4. `04_fusion` → tareas `cambio_clases`, `cambio_final`
5. `05_superficie` → tarea `superficie_afectada` (CSV en Drive)
6. `06_validacion` → tareas `puntos_validacion`, `matriz_confusion` (CSV en Drive). Después poner `USAR_ASSET = true`: el script deja de leer los puntos dibujados en los imports y usa los del asset `puntos_validacion`, así la validación siempre se hace con los mismos puntos y no se vuelve a crear la tarea de exportarlos.

Los assets ya están exportados y son públicos, así que cualquier script puede ejecutarse directamente sin repetir los anteriores.

## Assets

Todos en `projects/apait-592700/assets/`, a 10 m en EPSG:32645.

| Asset | Tipo | Lo crea | Lo usan | Contenido |
|-------|------|---------|---------|-----------|
| `aoi` | Tabla | 01 | 02–06 | Polígono de la zona de estudio (Timure–Bidur) |
| `s2_pre` | Imagen | 01 | 02, 06 | Compuesto S2 PRE (15 jul – 25 ago 2026), bandas B2, B3, B4, B8, B11, B12 |
| `s2_post` | Imagen | 01 | 02, 06 | Compuesto S2 POST (28 sep – 15 oct 2026) |
| `cambio_optico` | Imagen | 02 | 04 | 1 = cambio óptico |
| `cambio_radar` | Imagen | 03 | 04 | 1 = cambio radar (unión ASC 85 + DESC 19) |
| `cambio_clases` | Imagen | 04 | 05, 06 | 0 sin cambio, 1 solo óptico, 2 solo radar, 3 ambos |
| `cambio_final` | Imagen | 04 | 05, 06 | 1 = área afectada final |
| `puntos_validacion` | Tabla | 06 | 06 | Puntos fotointerpretados (`clase`: 1 afectado, 0 no afectado) |

## Fechas y parámetros principales

| Parámetro | Valor | Script |
|-----------|-------|--------|
| Evento | 26 ago 2026 | — |
| PRE / POST Sentinel-1 | 1 jun – 25 ago / 1.ª pasada entre 26 ago y 10 sep 2026 | 01, 03 |
| PRE / POST Sentinel-2 | 15 jul – 25 ago / 28 sep – 15 oct 2026 | 01 |
| Máscara de nubes | Cloud Score+ `cs_cdf` ≥ 0,6 | 01 |
| Nieve excluida | NDSI ≥ 0,4 en PRE o POST | 02 |
| Pendiente máxima radar | 15° (SRTM) | 03 |
| Agua permanente excluida | JRC occurrence > 80 % | 03 |
| Filtro speckle | Mediana focal, 50 m de radio | 03 |
| Umbrales | Otsu (02, 03); 3 dB de bibliografía para comparar (03) | 02, 03 |
| Mancha mínima | 10 píxeles conectados (0,1 ha) | 02, 03, 04 |
