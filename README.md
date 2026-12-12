# APAIT · Grupo I · Colapso glaciar del Langtang Lirung y crecida del Trishuli (Nepal)

Cartografía del área afectada por el colapso glaciar del 26 de agosto de 2026 en la ladera norte del Langtang Lirung (flujo por el Lhende Khola, Bhote Koshi y Trishuli, de Timure a Bidur), combinando cambio óptico (Sentinel-2) y radar (Sentinel-1) en Google Earth Engine.

**Earth Engine App (mapa interactivo):** https://apait-592700.projects.earthengine.app/view/trishuli

## Estructura

| Carpeta    | Contenido      |
|------------|----------------|
| `scripts/` | Scripts de GEE |

## Scripts → figuras / números

| Script | Qué genera |
|--------|------------|
| `scripts/01_aoi_datos` | Zona de estudio (polígono y área en km²); nº de imágenes S1 por órbita y S2 por periodo; compuestos S2 PRE/POST sin nubes (Cloud Score+) y capas de nº de observaciones válidas |
| `scripts/02_optico_cambio` | dNDVI, dBrillo, histogramas, umbrales de Otsu y área de cambio óptico |
| `scripts/03_radar_s1` | Cambio VV POST − PRE por órbita (ASC 85, DESC 19), histogramas, umbral de Otsu vs 3 dB, ha por órbita y de la unión |
| `scripts/04_fusion` | Unión óptico OR radar, limpieza ≥ 10 píxeles y clases por sensor |
| `scripts/05_superficie` | Superficie afectada final (ha, km², % de la zona), ha por clase de sensor, por distrito y por cobertura del suelo previa (ESA WorldCover 2021, con gráfico), y mapa final con leyenda |
| `scripts/06_validacion` | Matriz de confusión con puntos fotointerpretados sobre S2, exactitud global, kappa, exactitud de productor y usuario, aciertos por sensor y mapa de aciertos/fallos. Sección 8: clasificación Random Forest comparada con el umbral (matrices sobre los mismos puntos de prueba, importancia de variables, superficie y mapa de acuerdo) |

## Orden de ejecución

Cada script lee los assets que exporta el anterior. Para reproducir todo desde cero, ejecutar en orden y lanzar sus tareas (pestaña **Tasks**) antes de pasar al siguiente:

1. `01_aoi_datos` → tareas `aoi`, `s2_pre`, `s2_post`
2. `02_optico_cambio` → tarea `cambio_optico`
3. `03_radar_s1` → tarea `cambio_radar`
4. `04_fusion` → tareas `cambio_clases`, `cambio_final`
5. `05_superficie` → cifras en la consola y mapa final con leyenda (no exporta nada)
6. `06_validacion` → tarea `puntos_validacion`; métricas en la consola. Después poner `USAR_ASSET = true`: el script deja de leer los puntos dibujados en los imports y usa los del asset `puntos_validacion`, así la validación siempre se hace con los mismos puntos y no se vuelve a crear la tarea de exportarlos.

Los assets ya están exportados y son públicos, así que cualquier script puede ejecutarse directamente sin repetir los anteriores.

## Assets

| Asset | Contenido | Generado por | Usado en |
|---|---|---|---|
| [`projects/apait-592700/assets/aoi`](https://code.earthengine.google.com/?asset=projects/apait-592700/assets/aoi) | Zona de estudio (61,3 km²) | 01 | 02, 03, 04, 05, 06 |
| [`projects/apait-592700/assets/s2_pre`](https://code.earthengine.google.com/?asset=projects/apait-592700/assets/s2_pre) | Compuesto Sentinel-2 PRE | 01 | 02, 06 |
| [`projects/apait-592700/assets/s2_post`](https://code.earthengine.google.com/?asset=projects/apait-592700/assets/s2_post) | Compuesto Sentinel-2 POST | 01 | 02, 06 |
| [`projects/apait-592700/assets/cambio_optico`](https://code.earthengine.google.com/?asset=projects/apait-592700/assets/cambio_optico) | Cambio detectado con Sentinel-2 | 02 | 04 |
| [`projects/apait-592700/assets/cambio_radar`](https://code.earthengine.google.com/?asset=projects/apait-592700/assets/cambio_radar) | Cambio detectado con Sentinel-1 (ASC + DESC) | 03 | 04 |
| [`projects/apait-592700/assets/cambio_clases`](https://code.earthengine.google.com/?asset=projects/apait-592700/assets/cambio_clases) | Clases: solo óptico / solo radar / ambos | 04 | 05, 06 |
| [`projects/apait-592700/assets/cambio_final`](https://code.earthengine.google.com/?asset=projects/apait-592700/assets/cambio_final) | Zona afectada final (óptico OR radar) | 04 | 05, 06 |
| [`projects/apait-592700/assets/puntos_validacion`](https://code.earthengine.google.com/?asset=projects/apait-592700/assets/puntos_validacion) | 210 puntos fotointerpretados (105 + 105) | 06 | 06 (con `USAR_ASSET = true`) |

Todos los rásters están a 10 m en EPSG:32645.

## Fechas y parámetros principales

| Parámetro | Valor | Script |
|-----------|-------|--------|
| Evento | 26 ago 2026 | — |
| PRE / POST Sentinel-1 | 1 jun – 25 ago / 1.ª pasada entre 26 ago y 10 sep 2026 | 01, 03, 06 |
| PRE / POST Sentinel-2 | 15 jul – 25 ago / 28 sep – 15 oct 2026 | 01 |
| Máscara de nubes | Cloud Score+ `cs_cdf` ≥ 0,6 | 01 |
| Nieve excluida | NDSI ≥ 0,4 en PRE o POST | 02 |
| Pendiente máxima radar | 15° (SRTM) | 03 |
| Agua permanente excluida | JRC occurrence > 80 % | 03 |
| Filtro speckle | Mediana focal, 50 m de radio | 03, 06 |
| Umbrales | Otsu (02, 03); 3 dB de bibliografía para comparar (03) | 02, 03 |
| Mancha mínima | 10 píxeles conectados (0,1 ha) | 02, 03, 04 |
| Distritos | geoBoundaries ADM2 (GAUL nivel 2 en Nepal solo llega a zona); píxeles en huecos entre polígonos asignados al distrito más cercano | 05 |
| Cobertura del suelo | ESA WorldCover v200 (2021, última versión disponible en GEE) | 05 |
| Random Forest | `smileRandomForest(100)`; predictores dNDVI, dBrillo, ΔVV ASC y DESC; 70 % de los puntos para entrenar y 30 % para probar (semilla 7) | 06 |
