# Datos del proyecto

Esta carpeta contiene los datos del análisis inmobiliario.

**La carpeta se crea sola y los archivos se descargan solos.** El notebook descarga todas las fuentes por código mediante `urllib`, tal como lo exige el enunciado de la prueba, de modo que no se requiere ninguna descarga manual previa. La función `descargar()` verifica si el archivo ya existe antes de bajarlo, por lo que el notebook puede re-ejecutarse sin volver a descargar nada.

Los archivos de datos **no se encuentran incluidos en el repositorio** debido a su volumen.

---

## Estructura

El notebook usa una carpeta plana, definida en la constante `DATA = "data"`:

```text
data/
│
├── README.md
├── upl.json
├── inmuebles_full.csv.gz
├── construcciones.zip
├── CONST.geojson          (extraído de construcciones.zip)
├── predios.zip
├── experimento_1.csv
└── experimento_2.csv
```

Si se desea cambiar la ubicación, basta con modificar la constante `DATA` en la celda de preparación del entorno del notebook.

---

## Fuentes

| Archivo | Fuente | Contenido |
|---|---|---|
| `upl.json` | Datos Abiertos Bogotá | Unidades de Planeamiento Local (33 polígonos) |
| `inmuebles_full.csv.gz` | Fuente entregada en la prueba | Publicaciones inmobiliarias en portales web |
| `construcciones.zip` | Datos Abiertos Bogotá | Construcciones catastrales (2.418.647 polígonos) |
| `predios.zip` | Datos Abiertos Bogotá | Predios catastrales (tabla alfanumérica, 51 columnas) |
| `experimento_1.csv` | Google Drive (prueba) | Experimento de conversión |
| `experimento_2.csv` | Google Drive (prueba) | Experimento de velocidad de decisión |

Los enlaces exactos están declarados como constantes dentro del notebook (`URL_UPL`, `URL_INMUEBLES`, `URL_CONSTRUCCIONES`, `URL_PREDIOS`, `URL_EXP1`, `URL_EXP2`).

### Nota sobre el enlace de predios

El enlace de predios catastrales indicado en el enunciado de la prueba ya no está publicado en el portal:

```text
predios_csv_1020.zip     (no disponible)
```

Se utiliza en su reemplazo el recurso vigente del mismo conjunto de datos:

```text
tpredio.csv.0625.zip     (corte junio de 2025)
```

---

## Tamaño de los datos

| Archivo | Comprimido | Descomprimido |
|---|---:|---:|
| `upl.json` | — | 1.9 MB |
| `inmuebles_full.csv.gz` | 29.9 MB | — |
| `construcciones.zip` → `CONST.geojson` | 298.1 MB | 1.7 GB |
| `predios.zip` → `TPREDIO.csv` | 163.1 MB | 1.4 GB |
| `experimento_1.csv` | — | 0.13 MB |
| `experimento_2.csv` | — | 0.13 MB |

La descarga completa suma aproximadamente **495 MB**, y tras extraer el GeoJSON de construcciones la carpeta ocupa alrededor de **2.1 GB**. Por esta razón estos archivos no se almacenan en GitHub.

---

## Procesamiento

Debido al volumen de información, el procesamiento de los archivos de mayor tamaño se realizó **localmente**.

Para optimizar el consumo de memoria se utilizaron las siguientes estrategias:

- **Lectura por partes.** `TPREDIO.csv` se lee con `chunksize=500_000` y `CONST.geojson` se recorre con `pyogrio` en bloques de 300.000 registros.
- **Selección de columnas.** De las 51 columnas de predios se cargan 8, y de los 12 campos de construcciones se cargan 2. La justificación de cada selección está documentada en el notebook.
- **Reducción dentro de cada bloque.** En el recorrido de construcciones, cada bloque se reduce inmediatamente a un punto representativo por lote y se cruza con las UPLs, descartando la geometría antes de pasar al siguiente bloque.
- **Muestreo para exploración.** La caracterización de las 51 columnas de predios se hace sobre una muestra de 200.000 filas, sin cargar el archivo completo.

Con estas estrategias el consumo de memoria del procesamiento catastral se mantiene por debajo de **500 MB**, frente a los varios GB que requeriría cargar los archivos completos.

---

## Archivos excluidos de Git

Los datos originales y archivos pesados están excluidos mediante `.gitignore`:

```gitignore
data/
*.csv
*.geojson
*.zip
*.parquet
```

La regla `data/` excluye la carpeta completa. Si se desea versionar este `README.md`, debe agregarse una excepción:

```gitignore
data/
!data/README.md
```

---

## Reproducibilidad

Para reproducir el análisis:

1. Clonar el repositorio.
2. Instalar las dependencias indicadas en el `README.md` principal.
3. Ejecutar el notebook desde el inicio.

No hay paso de descarga manual: las fuentes se obtienen desde el propio notebook. La preparación, transformación y análisis de los datos se encuentran documentados paso a paso, incluyendo el diccionario de variables de cada fuente y la justificación de las columnas seleccionadas.
