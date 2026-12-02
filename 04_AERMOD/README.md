# 04_AERMOD — Modelación de dispersión atmosférica

## Descripción

Este módulo contiene las configuraciones de entrada, archivos de ejecución, resultados y herramientas de procesamiento correspondientes a las simulaciones de dispersión atmosférica realizadas con **AERMOD**.

El objetivo principal es comparar dos representaciones de una fuente de emisión:

1. **Fuente de área poligonal (AREAPOLY):** representa la emisión distribuida sobre una superficie delimitada por un polígono.
2. **Fuente puntual (POINT):** representa la emisión concentrada en una ubicación específica.

Ambas configuraciones utilizan las mismas condiciones meteorológicas y redes de receptores, con el propósito de analizar las diferencias espaciales y temporales en los campos de concentración obtenidos.

## Estructura del módulo

```text
04_AERMOD/
├── AERMOD.INP
├── Fuente_AreaPoly.inp
├── Fuente_Puntual.inp
├── AERMOD.out
├── AreaPoly.out
├── Fuente_AreaPoly.out
├── Fuente_Puntual.out
├── aermod_monteria.err
├── aermod.exe
├── corrida2.py
├── isolineas01.py
├── leer_aermod_bin.py
└── ...
```

La estructura definitiva puede organizarse en subdirectorios para separar configuraciones, resultados y herramientas de procesamiento.

## Configuraciones de simulación

### 1. Fuente de área poligonal

Archivo de configuración:

`Fuente_AreaPoly.inp`

La fuente se representa mediante el tipo `AREAPOLY`, utilizando vértices que delimitan la superficie de emisión.

Esta configuración permite estudiar la dispersión atmosférica asociada a una emisión distribuida espacialmente.

### 2. Fuente puntual

Archivo de configuración:

`Fuente_Puntual.inp`

La fuente se representa mediante el tipo `POINT`, localizada en las coordenadas definidas para el receptor de referencia F01.

Esta configuración permite analizar la dispersión de una emisión concentrada en una ubicación determinada.

## Configuración meteorológica

Las dos simulaciones utilizan los archivos meteorológicos generados mediante el procesamiento WRF–MMIF–AERMET:

- `aermet_LL_wrf.SFC`: datos meteorológicos de superficie.
- `aermet_LL_wrf.PFL`: perfiles meteorológicos verticales.

Periodo de simulación:

**1 de junio de 2025 – 30 de junio de 2025.**

Los archivos meteorológicos se generan en el módulo `03_AERMET`.

## Redes de receptores

Se utilizan dos redes cartesianas de receptores:

| Red | Dimensiones | Espaciamiento |
|---|---:|---:|
| CAR1 | 20 × 20 | 50 m |
| CAR2 | 31 × 34 | 500 m |

Ambas configuraciones utilizan las mismas redes para facilitar la comparación espacial de los resultados.

## Archivos de resultados

Las salidas de AERMOD incluyen:

- Archivos `.out`: resultados de ejecución y concentraciones.
- Archivos `.err`: mensajes de diagnóstico y advertencias.
- Archivos `.bin`: resultados binarios para procesamiento posterior.
- Archivos `.plt`: resultados de postprocesamiento.
- Archivos `.csv`: estadísticas y concentraciones procesadas.
- Archivos `.gpkg`: resultados geoespaciales para su visualización en QGIS.
- Archivos `.html`: mapas y herramientas de visualización interactiva.

Los resultados deben asociarse siempre con su configuración de entrada correspondiente, evitando mezclar las simulaciones de fuente puntual y fuente areal.

## Herramientas de procesamiento

El módulo incluye scripts desarrollados en Python para:

- Lectura y procesamiento de archivos binarios de AERMOD.
- Extracción de concentraciones.
- Generación de isolíneas.
- Procesamiento de resultados horarios y promedios temporales.
- Exportación de resultados geoespaciales.
- Visualización y análisis de resultados.

## Dependencias

- AERMOD.
- Python 3.
- NumPy.
- Pandas.
- Matplotlib.
- QGIS / PyQGIS, para los procesos geoespaciales.

## Relación con otros módulos

Este módulo forma parte del flujo de trabajo WRF–AERMOD–AP-42:

| Módulo | Descripción |
|---|---|
| `01_AERMAP` | Procesamiento del terreno y generación de receptores. |
| `02_MMIF` | Conversión de datos meteorológicos WRF al formato requerido por los modelos de dispersión. |
| `03_AERMET` | Procesamiento y preparación de archivos meteorológicos de superficie y perfiles verticales. |
| `04_AERMOD` | Modelación de dispersión atmosférica y procesamiento de resultados. |
| `05_QGIS` | Análisis y visualización geoespacial. |
| `06_scripts` | Herramientas complementarias de automatización. |

## Consideraciones

Los archivos de configuración y resultados deben conservar su correspondencia para garantizar la trazabilidad de cada simulación.

Los resultados de una ejecución que haya terminado con errores fatales no deben considerarse resultados validados. Antes de utilizar los archivos de salida en análisis posteriores, es necesario comprobar el estado de ejecución de AERMOD y sus mensajes de diagnóstico.

---

**Proyecto:** WRF-AERMOD-AP42-workflow  
**Modelo de dispersión:** AERMOD  
**Procesamiento meteorológico:** WRF – MMIF – AERMET
