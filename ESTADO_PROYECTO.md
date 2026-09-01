# AERMOD MONTERÍA — ESTADO DEL PROYECTO

## 1. Información general

Proyecto: Modelación de dispersión atmosférica con AERMOD
Ubicación: Montería, Córdoba, Colombia

## 2. Sistema de coordenadas

CRS:
WGS 84 / UTM zone 18N

EPSG:
32618

## 3. Flujo de modelación

WRF → MMIF → AERMET → AERMOD

## 4. Estaciones de servicio

Fuente de datos:
Datos gubernamentales de despachos de combustible.

Estaciones identificadas:
44

Volumen utilizado en escenario B1:
531671 gal/año

Productos:
Gasolina corriente + gasolina extra

Biodiesel:
Excluido del escenario B1.

## 5. Selección de estación representativa

Criterio:
Mediana del área de los polígonos de las estaciones.

Área mediana:
183 m²

Estación seleccionada:
No. 29

Ubicación:
Variante Oriental de Montería

OSM ID:
way/1025588806

Área:
183 m²

Geometría:
Polígono real de la estación.

## 6. Emisiones

Contaminante:
VOC

Emisión anual provisional:
10260.9 lb/año

Tasa total:
0.147 g/s

Área:
183 m²

Tasa superficial:
8.03E-04 g/(s·m²)

## 7. Fuentes AERMOD

### F01

Tipo:
POINT

Estado:
Fuente existente / escenario previo.

### MI_FUENTE

Tipo:
AREAPOLY

Área:
183 m²

Tasa superficial:
8.03E-04 g/(s·m²)

Altura propuesta:
4 m

Estado:
EN DESARROLLO

## 8. QA/QC

Pendientes:

- verificar parámetros completos de SRCPARAM;
- justificar altura de emisión;
- verificar POLLUTID;
- revisar EMISFACT;
- ejecutar AERMOD;
- revisar archivos de salida;
- verificar concentraciones;
- documentar resultados.

## 9. Decisiones técnicas cerradas

D01 — Se utilizarán 44 estaciones identificadas espacialmente.

D02 — La estación representativa se seleccionará mediante la mediana del área.

D03 — Área mediana = 183 m².

D04 — Estación representativa = estación No. 29.

D05 — OSM ID = way/1025588806.

D06 — Se utilizará la geometría real del polígono.

## 10. Decisiones pendientes

P01 — Parámetros definitivos de SRCPARAM para MI_FUENTE.

P02 — Justificación de la altura de emisión de 4 m.

P03 — Configuración definitiva del contaminante.

P04 — Perfil temporal de emisiones.

P05 — EMISFACT.

P06 — QA/QC de resultados AERMOD.

## 11. Regla de trabajo

Toda modificación importante debe quedar registrada.

No se incorporarán tecnologías, modelos, herramientas o supuestos únicamente para aumentar la complejidad del proyecto.

La prioridad es:

credibilidad técnica > cantidad de proyectos

evidencia verificable > afirmaciones

calidad > complejidad

reproducibilidad > apariencia

criterio profesional > uso indiscriminado de herramientas

valor para empleabilidad > cantidad de código
