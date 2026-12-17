# Geovisualizador · Santuario de la Naturaleza Río Cruces

Visor de los proyectos SEIA con influencia en el Santuario de la Naturaleza Río Cruces y Chorocamayo
(Valdivia y San José de la Mariquina, Región de Los Ríos). Streamlit + Folium.

## Archivos del repositorio (todos en la raíz)
- `app.py`
- `requirements.txt`
- `README.md`
- `Fuentes_y_proyectos_Santuario_Rio_Cruces.xlsx` (hoja «Proyectos influencia»)
- `fondo.jpg`: imagen de la portada. Para usar una foto real del santuario, reemplázala por otra con el
  mismo nombre (horizontal, idealmente 2400 × 900 px o más) y cambia el crédito en `app.py` (busca «credito»).
- `.streamlit/config.toml`: colores y tipografía del tema. La carpeta `.streamlit` debe subirse tal cual.

Opcionales (en la raíz o en `data/`):
- `zonificacion_santuario.geojson`: zonificación CONAF 2019 (9 zonas). Aparece en la pestaña «🗺️ Zonas».
  Puede venir en lon/lat o en UTM 18S/19S: la app detecta el huso sola.
- `santuario_limite.geojson`: límite del santuario. Si existe, reemplaza al polígono incrustado en `app.py`.

## Carpetas
- `img/`: fotos de la portada, galería de especies, figura de CONAF y logos (reemplazables con el mismo nombre).
- `data/`: zonificación del santuario (CONAF 2019), red hídrica por zona y área de influencia.
- `capas/`: cualquier GeoJSON que se ponga aquí aparece solo en «Capas del mapa» (en lon/lat, UTM 18S/19S o Web Mercator).
  Hoy trae la cuenca del río Valdivia, la Región de Los Ríos y las subsubcuencas.

## Capas incrustadas en `app.py`
- Área de influencia CONAF 2019 (digitalizada de la Fig. 40 del Plan de Manejo, aproximada).
- Polígono del santuario (digitalizado del mapa CONAF de monitoreo de agua, 2023).
- Puntos de monitoreo de agua E1–E10 (mapa CONAF, 08/11/2023).
- Límites de las áreas de vigilancia de la Norma Secundaria de Calidad Ambiental de la cuenca del río
  Valdivia (DS 21/2024 MMA, Tabla 1). Son límites de tramo, no estaciones de muestreo.
- Comunas de Valdivia y Mariquina (caracena/chile-geojson).

## Publicar
https://share.streamlit.io → Create app → repositorio, rama `main`, archivo `app.py`.
Después de subir un GeoJSON nuevo, usar «Reboot app» para que la app lo lea.
