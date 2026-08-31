# Análisis Inmobiliario – Bogotá

Proyecto de análisis exploratorio, espacial y predictivo del mercado inmobiliario en Bogotá.

El objetivo es identificar patrones geográficos asociados al valor de los inmuebles y construir un modelo de Machine Learning para estimar su precio de publicación a partir de sus características y ubicación.

---

## Objetivos

- Analizar la distribución de la oferta inmobiliaria en Bogotá.
- Identificar patrones espaciales en el valor por metro cuadrado.
- Evaluar autocorrelación espacial mediante **I de Moran**.
- Detectar clústeres espaciales mediante **LISA**.
- Construir un modelo baseline de estimación de precios.
- Entrenar un modelo predictivo con **LightGBM**.
- Evaluar el desempeño mediante **MAPE y RMSE**.
- Validar la estabilidad temporal del modelo.
- Identificar segmentos donde existe mayor error predictivo.

---

## Metodología

El análisis se desarrolló en las siguientes etapas:

1. Carga y preparación de datos.
2. Limpieza y transformación de variables.
3. Análisis exploratorio de datos (EDA).
4. Análisis geoespacial.
5. Autocorrelación espacial mediante I de Moran.
6. Identificación de clústeres locales mediante LISA.
7. Construcción de un modelo baseline.
8. Entrenamiento de LightGBM.
9. Evaluación mediante MAPE y RMSE.
10. Validación temporal.
11. Análisis de errores y limitaciones.

---

## Principales resultados

### Análisis espacial

Se encontró una **autocorrelación espacial positiva y estadísticamente significativa** en el valor por metro cuadrado:

- **Moran's I:** 0.565
- **p-value:** 0.001

Esto indica que zonas con valores similares por metro cuadrado tienden a encontrarse geográficamente próximas.

Mediante LISA se identificaron clústeres locales de zonas con valores altos (**High-High**) y bajos (**Low-Low**).

### Modelo predictivo

El modelo baseline obtuvo:

| Modelo | MAPE | RMSE |
|---|---:|---:|
| Baseline | 24.09% | $281.1 MM |
| LightGBM | **12.40%** | **$178.7 MM** |

LightGBM reduce considerablemente el error respecto al modelo de referencia.

La validación temporal obtuvo:

**MAPE = 12.81%**

El resultado cercano al obtenido en la partición inicial evidencia estabilidad del desempeño al evaluar el modelo sobre observaciones posteriores en el tiempo.

### Variables relevantes

Entre las variables con mayor importancia predictiva se encuentran:

- Área del inmueble.
- Latitud.
- Longitud.
- Número de baños.
- Ubicación por UPL.

El análisis de errores también mostró un mayor MAPE en casas que en apartamentos y un incremento del error en los extremos de la distribución de precios.

---

## Estructura del proyecto

```text
analisis-inmobiliario/
│
├── README.md
├── prueba_datascience.ipynb
├── pyproject.toml
├── uv.lock
├── requirements.txt
├── .gitignore
│
└── data/
    ├── README.md
    ├── raw/
    ├── processed/
    └── outputs/
```

Los archivos originales de mayor tamaño no se incluyen en el repositorio.

La información sobre las fuentes y descarga de los datos se encuentra en:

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

Este comando crea automáticamente el entorno `.venv` e instala las dependencias definidas en `pyproject.toml` utilizando las versiones registradas en `uv.lock`.

### Ejecutar el notebook

```bash
uv run jupyter notebook
```

Luego abrir:

```text
prueba_datascience.ipynb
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

> El entorno utilizado durante el desarrollo fue `uv`, por lo que esta es la opción recomendada para garantizar una mayor reproducibilidad.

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
prueba_datascience.ipynb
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

Posteriormente, ejecutar las celdas del notebook de forma secuencial.

### Consideración sobre los datos

Parte del análisis utiliza archivos de gran tamaño:

- CSV descomprimido: aproximadamente **1.4 GB**.
- GeoJSON descomprimido: aproximadamente **1.7 GB**.
- Aproximadamente **2.4 millones de construcciones**.

Debido al volumen de información, el procesamiento completo se realizó **localmente**, utilizando lectura por partes y seleccionando únicamente las columnas necesarias para optimizar el uso de memoria.

En Google Colab puede ser necesario adaptar la carga de estos archivos de acuerdo con los recursos disponibles en la sesión.

---

## Dependencias principales

Entre las principales librerías utilizadas se encuentran:

```text
pandas
numpy
matplotlib
geopandas
pyogrio
esda
libpysal
mapclassify
lightgbm
scikit-learn
jupyter
```

Las dependencias del proyecto se encuentran documentadas en:

```text
pyproject.toml
uv.lock
requirements.txt
```

---

## Oportunidades de mejora

A partir de los resultados obtenidos, se identifican algunas oportunidades para continuar mejorando la capacidad predictiva del modelo:

- Incorporar **precios reales de cierre o transacción**, en lugar de utilizar únicamente precios de publicación, permitiendo estimaciones más cercanas al valor efectivo de mercado.

- Incorporar nuevas características del inmueble como **estrato, piso, estado, antigüedad detallada, valor de administración y características del lote**, que podrían explicar parte de la variabilidad actualmente no capturada.

- Profundizar el modelamiento de **casas**, segmento donde se observó un mayor error (MAPE de 17.5%) frente a apartamentos (11.1%).

- Evaluar estrategias específicas para los **inmuebles ubicados en los extremos de precio**, donde el modelo presenta una mayor variabilidad en sus predicciones.

- Comparar LightGBM con otros algoritmos como **XGBoost, CatBoost o Random Forest**, utilizando validación cruzada y optimización de hiperparámetros.

- Incorporar nuevas variables geoespaciales, como **distancia a vías principales, transporte público, zonas comerciales, parques y otros puntos de interés**, para capturar con mayor detalle el efecto de la ubicación.

- Implementar un proceso de **monitoreo de desempeño y data drift** si el modelo se lleva a producción, considerando que el comportamiento del mercado inmobiliario puede cambiar con el tiempo.

Estas mejoras permitirían evolucionar la solución hacia un modelo de valoración inmobiliaria más robusto y adaptable a nuevos datos.

---

## Reproducibilidad

Para reconstruir el entorno utilizado durante el desarrollo se recomienda ejecutar:

```bash
uv sync
```

El archivo `uv.lock` permite mantener las versiones específicas de las dependencias utilizadas en el proyecto.

---
