# MMIF — Conversión de WRF a formatos meteorológicos para AERMOD

**Montería, Córdoba, Colombia**

## Objetivo

Esta etapa convierte los resultados meteorológicos de **WRF** en archivos compatibles con el flujo de modelación atmosférica de **AERMET/AERMOD**, utilizando **MMIF 4.1.1**.

El flujo general del proyecto es:

```text
WRF
 ↓
MMIF
 ↓
AERMET / AERMOD
```

MMIF se utiliza para extraer y procesar las variables meteorológicas necesarias a partir de la salida de WRF.

## Configuración

Archivo principal:

```text
MMIF.INP
```

Parámetros principales de esta ejecución:

```text
Start       2025-05-30_12:00:00
Stop        2025-07-01_12:00:00
TimeZone    -05
METFORM     WRF
GRID        IJ 0 0 0 0
POINT       LATLON 8.816 -75.850
CLOUDCOVER  WRF
AER_MIXHT   MMIF
AER_USE_TSKC F
AER_USE_NEW  T
```

Se utilizaron 30 niveles verticales para la generación de los productos meteorológicos:

```text
AER_LAYERS 1 30
```

El límite superior de las capas meteorológicas se estableció en 4000 m.

## Punto meteorológico

El punto solicitado en `MMIF.INP` fue:

```text
Latitud:  8.816000° N
Longitud: 75.850000° W
```

El punto de la grilla WRF utilizado por MMIF en los productos generados fue:

```text
Latitud:  8.828934° N
Longitud: 75.845703° W
```

La ubicación efectiva aparece en los archivos de control de QAPLOT y en el encabezado del producto `AERMOD SFC`.

Por tanto, para la trazabilidad del procesamiento se conserva la diferencia entre la coordenada solicitada y la coordenada efectiva de la grilla WRF.

## Productos generados

Los principales productos de esta ejecución son:

```text
output/aermod_LL_wrf.info
output/aermod_LL_wrf.sfc
output/aermod_LL_wrf.pfl
```

### SFC

`aermod_LL_wrf.sfc` contiene los datos meteorológicos de superficie preparados por MMIF para su utilización en el flujo de modelación.

El encabezado identifica:

```text
MMIF VERSION 4.1.1 2024-10-30
```

### PFL

`aermod_LL_wrf.pfl` contiene los perfiles meteorológicos verticales generados a partir de WRF.

### INFO

`aermod_LL_wrf.info` documenta los archivos SFC y PFL asociados a esta ejecución.

## Control espacial y QAPLOT

MMIF generó archivos auxiliares para revisar espacialmente el procesamiento:

```text
output/test_wrf_domain.bln
output/test_wrf_points.dat
output/test_wrf_qaplot.km
```

`test_wrf_points.dat` permite verificar la ubicación utilizada para:

* AERMET ONSITE
* AERMET FSL
* AERMOD SFC
* AERMOD PFL

Los cuatro productos están asociados al mismo punto de la grilla WRF:

```text
X = 3.0000 km
Y = 9.0000 km
Lat = 8.828934°
Lon = -75.845703°
```

El archivo KML puede visualizarse en herramientas compatibles con KML para comprobar espacialmente el dominio WRF y los puntos utilizados durante el procesamiento.

## Datos de entrada

Los archivos `wrfout_*` y otros archivos NetCDF utilizados durante las pruebas son de gran tamaño y **no forman parte del repositorio Git**.

También se excluyen archivos de ejecuciones alternativas y pruebas anteriores.

El repositorio conserva la configuración y los productos necesarios para documentar esta etapa, mientras que los datos meteorológicos originales de WRF se mantienen fuera del control de versiones.

## Relación con las etapas siguientes

Los productos meteorológicos generados por MMIF alimentan la etapa de preparación meteorológica:

```text
WRF
 ↓
MMIF
 ├── AERMET
 │    ├── SFC
 │    └── PFL
 │
 └── productos meteorológicos para AERMOD
```

La información de terreno y elevación de receptores se obtiene independientemente mediante **AERMAP**.

## Reproducibilidad

Para reproducir esta etapa se requiere:

1. Una ejecución de WRF que cubra el período meteorológico indicado.
2. MMIF 4.1.1.
3. El archivo `MMIF.INP`.
4. Los archivos de salida WRF correspondientes.
5. La misma definición espacial del dominio WRF.

Los archivos de gran tamaño no se incluyen directamente en GitHub.

