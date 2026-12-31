# Focalización de Riesgo de Incumplimiento ante el Fenómeno de El Niño (`DIVIPOLA` × `CIIU Rev. 4 A.C.`)

Cuaderno **100 % autocontenido** en **R (`tidyverse` + `ggplot2` + `cluster` + `plotly` + `openxlsx`)** y **Quarto** con arquitectura en **dos capas**:

1. **Capa Estructural (`k = 4`, Silueta `>= 0.50`):** integra tres fuentes históricas independientes (`IDEAM Temperatura Máxima`, `IDEAM Precipitación Dic–Feb` y `UNGRD Emergencias 2019–2026`), construye el puntaje compuesto `0–100` y agrupa los **1.122 municipios** en **`Bajo`**, **`Medio`**, **`Alto`** y **`Muy Alto`**.
2. **Capa de Monitoreo en Tiempo Real (`57sv-p2fu`, umbral `3σ`):** calcula la media y desviación estándar histórica de 12 meses por municipio (`nsz2-kzcq`), evalúa las temperaturas máximas recientes de las estaciones automáticas del IDEAM (`57sv-p2fu`) y escala `+1` nivel en `riesgo_monitoreado` cuando el municipio supera `+3σ`.

## Entregables Excel en `salida/`

- `salida/riesgo_municipal_el_nino.xlsx`: **1.122 municipios** con códigos y nombres de municipio/departamento, las 3 variables base, `puntaje_riesgo`, `riesgo_estructural`, `umbral_3sd_c`, `temp_reciente_c`, `z_anomalia_actual`, `alerta_3sd` y `riesgo_monitoreado`.
- `salida/focalizacion_cartera_el_nino.xlsx`: libro Excel de 4 hojas (`Riesgo_Municipal`, `Alertas_3Sigma_Recientes`, `Resumen_Departamental` y `Catalogo_CIIU_502`).

## Renderizado

```bash
quarto render Cuaderno_Metodologia.qmd --to html
```
