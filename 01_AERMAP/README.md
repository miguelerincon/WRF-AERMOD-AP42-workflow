# AERMAP — Caracterización del terreno y receptores para AERMOD

**Montería, Córdoba, Colombia**

## 1. Objetivo

Esta etapa corresponde al procesamiento de la información de terreno y de los receptores utilizados posteriormente en la modelación con AERMOD.

El procesamiento con AERMAP permite:

- obtener las elevaciones del terreno;
- determinar la elevación de la fuente;
- definir las mallas de receptores;
- asignar la elevación del terreno a cada receptor y a la fuente.

## 2. Ubicación del estudio

El área de estudio se encuentra en Montería, Córdoba, Colombia.

La configuración utiliza:

- **Sistema de coordenadas de trabajo:** UTM zona 18N
- **Punto de anclaje:** 403907.0 E, 968376.0 N
- **Sistema geodésico de los DEM:** WGS 84

## 3. Modelo digital de elevación

AERMAP utiliza dos archivos DEM en formato GeoTIFF:

| Archivo | Dimensiones | Resolución | CRS | NoData |
|---|---:|---:|---|---:|
| `N08W076.tif` | 3601 × 3601 | 1 arc-second | WGS 84 | -32768 |
| `N08W077.tif` | 3601 × 3601 | 1 arc-second | WGS 84 | -32768 |

Los DEM no se incluyen en el repositorio público debido a su tamaño y a que corresponden a datos externos utilizados como insumo del procesamiento.

Los archivos utilizados se referencian directamente en la configuración de AERMAP:

```text
DATAFILE ../dem/N08W076.tif
DATAFILE ../dem/N08W077.tif
