# Análisis Inmobiliario – Bogotá

Proyecto de análisis exploratorio, espacial, predictivo y de inferencia causal sobre el mercado inmobiliario en Colombia.

El proyecto tiene tres frentes: identificar patrones geográficos asociados al valor de los inmuebles en Bogotá, construir un modelo de Machine Learning para estimar el precio de publicación a partir de las características y la ubicación, y evaluar dos experimentos de pricing para entregar una recomendación de negocio.

---

## Objetivos

**Análisis espacial y predictivo (puntos 1 a 6)**

- Descargar todas las fuentes por código, sin lectura de archivos locales.
- Analizar la distribución de la oferta inmobiliaria en Bogotá.
- Identificar patrones espaciales en el valor por metro cuadrado.
- Evaluar autocorrelación espacial mediante **I de Moran**.
- Detectar clústeres espaciales mediante **LISA**.
- Construir un modelo baseline de estimación de precios.
- Entrenar un modelo predictivo con **LightGBM**.
- Evaluar el desempeño mediante **MAPE y RMSE**.
- Validar la estabilidad temporal del modelo.
- Identificar segmentos donde existe mayor error predictivo.
- Cuantificar el stock de predios residenciales por UPL a partir del catastro y contrastarlo con la oferta publicada.

**Inferencia causal (puntos 7 y 8)**

- Validar el diseño de dos experimentos A/B antes de estimar cualquier efecto.
- Estimar el efecto de la variante B sobre la conversión y sobre la velocidad de decisión, con su intervalo de confianza.
- Entregar una recomendación de negocio sustentada sobre cada variante.

---

## Metodología

El análisis se desarrolló en las siguientes etapas:

1. Carga y preparación de datos.
2. Diccionario de variables y selección justificada de columnas por fuente.
3. Limpieza y transformación de variables.
4. Análisis exploratorio de datos (EDA).
5. Análisis geoespacial.
6. Autocorrelación espacial mediante I de Moran.
7. Identificación de clústeres locales mediante LISA.
8. Construcción de un modelo baseline.
9. Entrenamiento de LightGBM.
10. Evaluación mediante MAPE y RMSE.
11. Validación temporal.
12. Análisis de errores y limitaciones.
13. Procesamiento del catastro y conteo de predios residenciales por UPL.
14. Validación del diseño experimental y estimación de efectos causales.

Cada fuente se abre con un **diccionario de variables** (tipo, porcentaje de nulos, cardinalidad, ejemplo y descripción) antes de seleccionar columnas, de manera que la selección quede sustentada en los datos y no en un supuesto.

---

## Principales resultados

### Cobertura de datos

| Fuente | Registros |
|---|---:|
| Publicaciones inmobiliarias | 882.888 |
| Ofertas de venta únicas dentro de Bogotá | 170.123 |
| Construcciones catastrales procesadas | 2.418.647 |
| Predios residenciales identificados | 2.452.426 |
| Propiedades por experimento | 2.000 |

### Análisis espacial

Se encontró una **autocorrelación espacial positiva y estadísticamente significativa** en el valor por metro cuadrado:

- **Moran's I:** 0.565
- **p-value:** 0.001

Esto indica que zonas con valores similares por metro cuadrado tienden a encontrarse geográficamente próximas.

Mediante LISA se identificaron clústeres locales significativos (p < 0.05):

| Clúster | UPLs | Interpretación |
|---|---:|---|
| **High-High** | 7 | Corredor premium norte-oriental (Chapinero, Usaquén, Niza, Teusaquillo, entre otras) |
| **Low-Low** | 6 | Bloque sur-occidental de vivienda económica (Bosa, Porvenir, Patio Bonito, Kennedy, entre otras) |
| **Low-High** | 1 | Toberín: valor bajo rodeado de UPLs de valor alto |

El clúster Low-High es el hallazgo más accionable, ya que corresponde a la zona con mayor probabilidad de encontrar inmuebles con descuento frente a su entorno.

### Modelo predictivo

| Modelo | MAPE | RMSE |
|---|---:|---:|
| Baseline ($/m² por UPL × área) | 24.09% | $281.1 MM |
| LightGBM | **12.40%** | **$178.7 MM** |

LightGBM reduce considerablemente el error respecto al modelo de referencia.

La validación temporal obtuvo:

**MAPE = 12.81%**

El resultado cercano al obtenido en la partición inicial evidencia estabilidad del desempeño al evaluar el modelo sobre observaciones posteriores en el tiempo, y descarta que el desempeño provenga de fuga de información entre las particiones.

### Variables relevantes

Entre las variables con mayor importancia predictiva se encuentran:

- Área del inmueble.
- Latitud.
- Longitud.
- Relación baños por habitación (`banos_x_hab`).
- Ubicación por UPL.

El análisis de errores también mostró un mayor MAPE en casas (17.5%) que en apartamentos (11.1%) y un incremento del error en los extremos de la distribución de precios.

### Stock catastral frente a oferta publicada

Se identificaron **2.452.426 predios residenciales**, de los cuales el **99.3%** pudo asignarse a una UPL.

El stock de vivienda se distribuye de forma mucho más homogénea que la oferta publicada. Medido como ofertas publicadas por cada 1.000 predios residenciales, la diferencia entre zonas es de dos órdenes de magnitud:

| UPL | Ofertas por 1.000 predios |
|---|---:|
| Usaquén | 371.5 |
| Chapinero | 300.5 |
| Rafael Uribe | 6.2 |
| Lucero | 3.9 |

Esto implica que las fuentes de portales web sobrerrepresentan el norte de la ciudad, lo cual constituye a la vez una limitación del modelo predictivo y una oportunidad comercial en las zonas poco cubiertas por canales digitales.

### Experimentos

**Experimento 1 – conversión**

La aleatorización no fue exitosa: el estrato quedó desbalanceado entre los grupos (p < 1e-16), y el estrato es el principal predictor de la conversión.

| Estimación | Efecto | IC 95% | p-value |
|---|---:|---|---:|
| Diferencia simple | +6.6 pp | [+2.9, +10.3] | 0.0005 |
| Ajustada por covariables pre-tratamiento | −0.8 pp | [−4.1, +3.2] | 0.66 |

**Recomendación: no escalar la variante B.** El resultado positivo inicial corresponde a composición de la muestra y no a un efecto de la variante. Se recomienda repetir el experimento con asignación estratificada. La variante sí duplica el agendamiento de visitas (OR = 2.03), pero esas visitas adicionales no se traducen en conversión.

**Experimento 2 – velocidad de decisión**

La aleatorización sí fue exitosa. Estimación principal mediante ANCOVA con covariables pre-tratamiento:

**Efecto = −0.71 días (IC 95%: −1.37 a −0.05; p = 0.036)**

**Recomendación: escalar la variante B si su costo marginal es bajo, y extender la medición antes de comprometer inversión.** El efecto es real pero pequeño, y el experimento tiene un MDE de 1.06 días, por lo que se encuentra en el límite de su capacidad de detección.

En ambos experimentos las variables se clasificaron previamente según el momento en que ocurren (pre-tratamiento, asignación, post-tratamiento y resultado). Las variables post-tratamiento (`agendo_visita` y `visitas_agendadas`) se analizan como métricas intermedias y no se utilizan como controles, ya que hacerlo sesga la estimación.

---

## Nota sobre las fuentes

El enlace de predios catastrales indicado en el enunciado (`predios_csv_1020.zip`) ya no se encuentra publicado en el portal de Datos Abiertos Bogotá. En su reemplazo se utiliza el recurso vigente del mismo conjunto de datos:

```text
tpredio.csv.0625.zip
```

El detalle de todas las fuentes se encuentra en `data/README.md`.

---

## Estructura del proyecto

```text
Prueba_DataScience/
│
├── README.md
├── Prueba_Data_Science_Habi.ipynb
├── pyproject.toml
├── requirements.txt
├── .gitignore
│
└── data/
    └── README.md
```

La carpeta `data/` se crea automáticamente al ejecutar el notebook y allí se descargan las fuentes. Los archivos de datos no se incluyen en el repositorio debido a su volumen.

La información sobre las fuentes y la descarga de los datos se encuentra en:

```text
data/README.md
```

---

# Ejecución del proyecto

El proyecto puede ejecutarse utilizando:

1. **uv (recomendado)**
2. Conda / Anaconda
3. Google Colab

---

## Opción 1 – uv (recomendado)

El proyecto fue desarrollado utilizando **uv** como gestor de entorno y dependencias.

Se utilizó `uv` porque permite:

- Crear entornos virtuales rápidamente.
- Gestionar las dependencias mediante `pyproject.toml`.
- Mantener versiones reproducibles mediante `uv.lock`.
- Facilitar la reconstrucción del entorno utilizado durante el desarrollo.

### Clonar el repositorio

```bash
git clone https://github.com/TU_USUARIO/analisis-inmobiliario.git
cd analisis-inmobiliario
```

### Instalar uv

En Windows PowerShell:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Alternativamente:

```bash
pip install uv
```

Verificar la instalación:

```bash
uv --version
```

### Instalar las dependencias

Desde la raíz del proyecto:

```bash
uv sync
```

Este comando crea automáticamente el entorno `.venv` e instala las dependencias definidas en `pyproject.toml`. La primera ejecución genera además el archivo `uv.lock`, que fija las versiones exactas y debe versionarse en el repositorio para garantizar la reproducibilidad.

### Ejecutar el notebook

```bash
uv run jupyter notebook
```

Luego abrir:

```text
Prueba_Data_Science_Habi.ipynb
```

También puede utilizarse:

```bash
uv run jupyter lab
```

---

## Opción 2 – Conda / Anaconda

Clonar el repositorio:

```bash
git clone https://github.com/TU_USUARIO/analisis-inmobiliario.git
cd analisis-inmobiliario
```

Crear el entorno:

```bash
conda create -n analisis-inmobiliario python=3.12 -y
```

Activarlo:

```bash
conda activate analisis-inmobiliario
```

Instalar las dependencias:

```bash
pip install -r requirements.txt
```

Ejecutar:

```bash
jupyter notebook
```

> El entorno utilizado durante el desarrollo fue `uv` sobre Python 3.13, por lo que esa es la opción recomendada para garantizar una mayor reproducibilidad. El proyecto es compatible con Python 3.12 o superior.

---

## Opción 3 – Google Colab

El notebook también puede ejecutarse utilizando Google Colab.

### Abrir desde GitHub

En Google Colab:

```text
Archivo → Abrir notebook → GitHub
```

Ingresar la URL del repositorio:

```text
https://github.com/TU_USUARIO/analisis-inmobiliario
```

y seleccionar el notebook:

```text
Prueba_Data_Science_Habi.ipynb
```

### Clonar desde Colab

También puede clonarse el proyecto ejecutando:

```python
!git clone https://github.com/TU_USUARIO/analisis-inmobiliario.git
%cd analisis-inmobiliario
```

Instalar las dependencias:

```python
!pip install -r requirements.txt
```

La primera celda del notebook también contiene la instrucción de instalación de las librerías que no vienen incluidas en Colab.

Posteriormente, ejecutar las celdas del notebook de forma secuencial.

### Consideración sobre los datos

Parte del análisis utiliza archivos de gran tamaño:

- CSV descomprimido: aproximadamente **1.4 GB**.
- GeoJSON descomprimido: aproximadamente **1.7 GB**.
- Aproximadamente **2.4 millones de construcciones**.

Debido al volumen de información, el procesamiento completo se realizó **localmente**, utilizando lectura por partes y seleccionando únicamente las columnas necesarias para optimizar el uso de memoria. Con estas estrategias el consumo de memoria del procesamiento catastral se mantiene por debajo de 500 MB.

Una vez descargados los datos, el notebook completo tarda aproximadamente **15 minutos** en ejecutarse, de los cuales la mayor parte corresponde al recorrido de las construcciones catastrales. La primera ejecución añade el tiempo de descarga de unos 495 MB.

En Google Colab puede ser necesario adaptar la carga de estos archivos de acuerdo con los recursos disponibles en la sesión.

---

## Dependencias principales

Entre las principales librerías utilizadas se encuentran:

```text
pandas
numpy
scipy
matplotlib
seaborn
geopandas
pyogrio
mapclassify
esda
libpysal
lightgbm
scikit-learn
statsmodels
jupyter
```

`scipy` y `statsmodels` son indispensables para los puntos 7 y 8, donde se realizan las pruebas de balance, las regresiones logísticas y la ANCOVA.

Las dependencias del proyecto se encuentran documentadas en:

```text
pyproject.toml
requirements.txt
```

---

## Oportunidades de mejora

A partir de los resultados obtenidos, se identifican algunas oportunidades para continuar mejorando la capacidad predictiva del modelo:

- Incorporar **precios reales de cierre o transacción**, en lugar de utilizar únicamente precios de publicación, permitiendo estimaciones más cercanas al valor efectivo de mercado.

- Incorporar nuevas características del inmueble como **estrato, piso, estado, antigüedad detallada, valor de administración y características del lote**, que podrían explicar parte de la variabilidad actualmente no capturada. Varias de estas se encuentran en el catastro y pueden cruzarse por CHIP.

- Profundizar el modelamiento de **casas**, segmento donde se observó un mayor error (MAPE de 17.5%) frente a apartamentos (11.1%).

- Evaluar estrategias específicas para los **inmuebles ubicados en los extremos de precio**, donde el modelo presenta una mayor variabilidad en sus predicciones.

- Comparar LightGBM con otros algoritmos como **XGBoost, CatBoost o Random Forest**, utilizando validación cruzada y optimización de hiperparámetros.

- Incorporar nuevas variables geoespaciales, como **distancia a vías principales, transporte público, zonas comerciales, parques y otros puntos de interés**, para capturar con mayor detalle el efecto de la ubicación.

- Estimar **intervalos de predicción** (por ejemplo mediante regresión cuantílica) en lugar de un único valor puntual, de manera que la valoración entregue un rango de negociación.

- Implementar un proceso de **monitoreo de desempeño y data drift** si el modelo se lleva a producción, considerando que el comportamiento del mercado inmobiliario puede cambiar con el tiempo.

- Adoptar **asignación estratificada** como estándar en los experimentos y definir el efecto mínimo detectable antes del lanzamiento, para evitar el problema identificado en el punto 7.

Estas mejoras permitirían evolucionar la solución hacia un modelo de valoración inmobiliaria más robusto y adaptable a nuevos datos.

---

## Reproducibilidad

Para reconstruir el entorno utilizado durante el desarrollo se recomienda ejecutar:

```bash
uv sync
```

El archivo `uv.lock` generado por ese comando permite mantener las versiones específicas de las dependencias utilizadas en el proyecto.

Todas las fuentes se descargan desde el propio notebook mediante `urllib`, por lo que no se requiere ninguna descarga manual previa. El notebook conserva las salidas de la última ejecución completa, realizada sin errores.

---
