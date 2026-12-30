# Focalización de Riesgo de Incumplimiento ante el Fenómeno de El Niño (`DIVIPOLA` × `CIIU Rev. 4 A.C.`)

Cuaderno **100 % autocontenido** en **R (`tidyverse` + `ggplot2` + `cluster` + `plotly` + `openxlsx`)** y **Quarto** que integra **tres dimensiones independientes y multi-fuente** (`Temperatura Máxima IDEAM`, `Precipitación Trimestre Seco IDEAM` y `Emergencias Históricas El Niño UNGRD`), construye un **Índice Compuesto (`0–100`)**, segmenta los **1.122 municipios de Colombia** mediante **K-Means validado por Análisis de Silueta (`> 0.50`)**, visualiza los grupos en un **gráfico de dispersión 3D interactivo** y cruza contra las **61 clases agrícolas** dentro de las **502 clases CIIU Rev. 4 A.C. (2022)** del DANE.

## Entregables Excel en `salida/`

- `salida/riesgo_municipal_el_nino.xlsx`: tabla con autofiltros nativos de Excel para los **1.122 municipios** (`codigo_municipio`, `nombre_municipio`, `codigo_departamento`, `nombre_departamento`, las 3 variables independientes, `puntaje_riesgo` y `riesgo`: `Alto`, `Medio` o `Bajo`).
- `salida/focalizacion_cartera_el_nino.xlsx`: libro Excel multipestaña (`Riesgo_Municipal`, `Catalogo_CIIU_502` y `Ejemplo_Cartera`).

## Renderizado

```bash
quarto render Cuaderno_Metodologia.qmd --to html
```
