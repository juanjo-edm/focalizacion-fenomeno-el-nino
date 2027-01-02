# Focalización de Riesgo de Incumplimiento ante el Fenómeno de El Niño (`DIVIPOLA` × `CIIU Rev. 4 A.C.`)

Cuaderno **100 % autocontenido** en **R (`tidyverse` + `ggplot2` + `cluster` + `scatterplot3d` + `plotly` + `leaflet` + `openxlsx`)** y **Quarto** con arquitectura en **dos capas**:

1. **Capa Estructural (`k = 4`, Silueta `>= 0.50`):** integra tres fuentes históricas independientes (`IDEAM Temperatura Máxima`, `IDEAM Precipitación Dic–Feb` y `UNGRD Emergencias 2019–2026`), construye el puntaje compuesto `0–100` y agrupa los **1.122 municipios** en **`Bajo`**, **`Medio`**, **`Alto`** y **`Muy Alto`**.
2. **Capa de Monitoreo en Tiempo Real (`57sv-p2fu`, umbral `3σ`):** calcula la media y desviación estándar histórica de 12 meses por municipio (`nsz2-kzcq`), evalúa las temperaturas máximas recientes de las estaciones automáticas del IDEAM (`57sv-p2fu`) y escala `+1` nivel en `riesgo_monitoreado` cuando el municipio supera `+3σ`.

## Entregables Excel en `salida/`

Cada tabla se guarda en su propio archivo Excel (una hoja por archivo, con tabla nativa y autofiltros):

- `salida/riesgo_municipal_el_nino.xlsx`: los 1.122 municipios con puntaje, riesgo estructural y monitoreo reciente (`3σ`).
- `salida/alertas_3sigma_recientes.xlsx`: municipios que hoy superan el umbral histórico de `+3σ`.
- `salida/resumen_departamental_el_nino.xlsx`: resumen agregado por departamento (33 departamentos).
- `salida/catalogo_ciiu_agricola_502.xlsx`: catálogo oficial de las 502 clases CIIU Rev. 4 A.C. con la marca del sector agrícola.

## Renderizado

```bash
quarto render Cuaderno_Metodologia.qmd --to html
```
