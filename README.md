# Focalización de riesgo agropecuario ante el Fenómeno de El Niño en Colombia

Metodología reproducible en R y Quarto (`Cuaderno_Metodologia.qmd`) que descarga, cruza y modela datos abiertos oficiales de Colombia para priorizar el riesgo climático del Fenómeno de El Niño en los 1.122 municipios del país (`DIVIPOLA`) y en las 502 actividades económicas oficiales (`CIIU Rev. 4 A.C. 2022`), lista para cruzar contra una cartera real de crédito.

Reporte interactivo publicado en Posit Connect Cloud: https://connect.posit.cloud/juanjoseecheverrydemendoza/content/01a2c57a-b3aa-7a0a-f55e-79475baed339

## Qué problema resuelve y cómo está diseñado

Durante el Fenómeno de El Niño, el deterioro del flujo de caja rural proviene de tres presiones físicas distintas que no siempre coinciden en el mismo territorio: picos de calor diurno, falta de lluvia en temporada seca y daños directos como incendios, desabastecimiento de agua o heladas en zonas altas. Medir solo temperatura confunde regiones cálidas pero muy lluviosas (como Chocó o la Amazonía) con regiones cálidas y secas (como el Caribe, los valles interandinos y la Orinoquía).

Para separar ambos comportamientos y sumar vigilancia reciente sin reentrenar ni desajustar la clasificación histórica en cada corrida, el cuaderno opera en dos capas complementarias:

1. Capa estructural (`k = 4`, silueta `>= 0.50`): combina el calor máximo diurno y la escasez de lluvia del trimestre más seco del año en Colombia (diciembre, enero y febrero, verificados sobre 5.458 estaciones del IDEAM) con las emergencias históricas de la UNGRD entre 2019 y 2026 (sequías, desabastecimiento o racionamiento de agua, incendios vegetales y heladas; excluyendo vendavales e inundaciones asociados a temporadas lluviosas). Las tres señales presentan baja correlación entre sí (`|r| <= 0.26`), se estandarizan en la misma dirección de riesgo para formar un puntaje de `0` a `100` (`puntaje_riesgo`) y se agrupan con K-Means en cuatro niveles (`Bajo`, `Medio`, `Alto` y `Muy Alto`) validados mediante el coeficiente de silueta promedio (`>= 0.50`, escala de Kaufman y Rousseeuw, 1990).
2. Capa de monitoreo reciente (últimos 30 días, umbral `3σ`): calcula para cada municipio su promedio anual y su desviación estándar mensual sobre los 12 meses históricos de temperatura máxima (`nsz2-kzcq`, con un piso mínimo de `0,5 °C` para evitar falsas alarmas en zonas ecuatoriales estables) y compara ese techo de tres desviaciones estándar contra el promedio de temperatura máxima registrado en los últimos 30 días por las estaciones automáticas del IDEAM (`57sv-p2fu`). Cuando un municipio iguala o supera `+3σ`, activa `alerta_3sd = "Sí"` y sube un escalón preventivo en `riesgo_monitoreado` (con tope en `Muy Alto`).

## Inicio rápido

Requisitos previos: R (`>= 4.3`) y Quarto (`>= 1.4`). Todo el flujo es autocontenido en un solo archivo `.qmd`, consulta las APIs oficiales en memoria mediante `httr` sin dejar archivos temporales en el proyecto y genera tanto el reporte HTML como las cuatro tablas de salida en `salida/`.

1. Instalar los paquetes de R requeridos:

```r
install.packages(c(
  "tidyverse", "httr", "jsonlite", "readxl", "sf",
  "cluster", "scatterplot3d", "plotly", "leaflet",
  "openxlsx", "scales", "knitr"
))
```

2. Renderizar el cuaderno completo a HTML autocontenido:

```bash
quarto render Cuaderno_Metodologia.qmd --to html
```

Al terminar (unos 30 segundos con conexión a internet), tendrás `Cuaderno_Metodologia.html` en la raíz y los cuatro libros de Excel actualizados dentro de `salida/`.

## Arquitectura y flujo de datos

```mermaid
flowchart TD
    subgraph Fuentes["1. Fuentes oficiales abiertas via httr"]
        F1["DANE DIVIPOLA gdxc-w37w"]
        F2["IDEAM Normales 1991 a 2020 nsz2-kzcq"]
        F3["UNGRD Emergencias 2019 a 2026"]
        F4["IDEAM Tiempo real 30 dias 57sv-p2fu"]
        F5["DANE CIIU Rev. 4 A.C. 2022 y geoBoundaries ADM1 y ADM2"]
    end

    subgraph Preparacion["2. Limpieza y cruce espacial en tidyverse y sf"]
        P1["Llaves de texto exactas: municipio 5d y dpto 2d"]
        P2["Asignacion espacial st_nearest_feature sin NAs"]
        P3["Filtro SoQL de 4 eventos El Nino y rescate DIVIPOLA"]
        P4["Marcacion de 61 clases agropecuarias entre 502 CIIU"]
    end

    subgraph Modelo["3. Modelamiento en dos capas y visualizacion"]
        M1["Puntaje 0 a 100 con 3 senales independientes"]
        M2["K-Means k = 4 validado con silueta >= 0.50"]
        M3["Umbral historico 12m de 3 sigma y escalamiento +1 nivel"]
        M4["Cubos 3D, control 3 sigma y mapas ggplot2 y Leaflet"]
    end

    subgraph Salidas["4. Archivos Excel independientes en salida/"]
        S1["riesgo_municipal_el_nino.xlsx"]
        S2["alertas_3sigma_recientes.xlsx"]
        S3["resumen_departamental_el_nino.xlsx"]
        S4["catalogo_ciiu_agricola_502.xlsx"]
    end

    F1 --> P1 --> P2 & P3
    F2 --> P2 --> M1 & M3
    F3 --> P3 --> M1
    F4 --> P2 --> M3
    M1 --> M2 --> M3 --> M4 & S1 & S2 & S3
    F5 --> P4 --> S4
    F5 --> M4
```

## Fuentes oficiales abiertas

Todas las consultas se realizan en línea sobre servicios públicos oficiales:

| Entidad | Conjunto de datos | Recurso | Uso dentro del cuaderno | Enlace directo |
| :--- | :--- | :---: | :--- | :--- |
| DANE | DIVIPOLA: listado municipal | `gdxc-w37w` | Universo oficial de 1.122 municipios y coordenadas de cabecera | https://www.datos.gov.co/d/gdxc-w37w |
| IDEAM | Normales climatológicas 1991 a 2020 | `nsz2-kzcq` | Temperatura máxima (trimestre seco y base anual `3σ`, 929 estaciones) y lluvia Dic-Feb (5.458 estaciones) | https://www.datos.gov.co/d/nsz2-kzcq |
| IDEAM | Estaciones automáticas y de terceros | `57sv-p2fu` | Promedio de temperatura máxima en los últimos 30 días para alertas `+3σ` | https://www.datos.gov.co/d/57sv-p2fu |
| UNGRD | Consolidado de emergencias 2019 a 2022 | `wwkg-r6te` | Conteo municipal de sequías, desabastecimiento, incendios vegetales y heladas | https://www.datos.gov.co/d/wwkg-r6te |
| UNGRD | Consolidado de emergencias 2023 a 2024 | `rgre-6ak4` | Continuidad histórica de eventos asociados a El Niño | https://www.datos.gov.co/d/rgre-6ak4 |
| UNGRD | Consolidado de emergencias V2 (2025+) | `2343-nuqp` | Eventos recientes con conciliación de códigos DIVIPOLA dañados en origen | https://www.datos.gov.co/d/2343-nuqp |
| DANE | Estructura detallada CIIU Rev. 4 A.C. (2022) | `.xlsx` oficial | Catálogo de 502 clases económicas y selección de las 61 clases de cadena agropecuaria | https://www.dane.gov.co/files/sen/nomenclatura/ciiu/Estructura-detallada-CIIU-4AC-2022.xlsx |
| geoBoundaries | Límites departamentales y municipales | `COL/ADM1` y `COL/ADM2` | Polígonos de los 33 departamentos y 1.122 municipios para mapas estáticos y dinámicos | https://www.geoboundaries.org/api/current/gbOpen/COL/ADM2/ |

## Estructura del repositorio y referencias al código

```text
.
├── Cuaderno_Metodologia.qmd                  # Cuaderno principal autocontenido (42 bloques <= 30 líneas)
├── img/
│   └── coeficiente_silueta.jpg               # Guía visual de interpretación del coeficiente de silueta
├── salida/
│   ├── riesgo_municipal_el_nino.xlsx         # Tabla municipal completa (1.122 filas)
│   ├── alertas_3sigma_recientes.xlsx         # Municipios que superan hoy +3 desviaciones estándar
│   ├── resumen_departamental_el_nino.xlsx    # Agregado territorial para los 33 departamentos
│   └── catalogo_ciiu_agricola_502.xlsx       # Las 502 clases CIIU con indicador de sector agrícola
├── manifest.json                             # Manifiesto de dependencias R para despliegue continuo
└── Focalizacion Fenomeno Del Niño.Rproj      # Proyecto de RStudio / Positron
```

El diseño del cuaderno evita funciones auxiliares externas y mantiene bloques breves precedidos por su explicación metodológica. Para ubicar cada componente dentro de `Cuaderno_Metodologia.qmd`, usa las etiquetas de bloque (`#| label:`):

| Etapa | Bloques clave en `Cuaderno_Metodologia.qmd` | Objetos principales generados |
| :--- | :--- | :--- |
| Configuración | `cargar-librerias`, `definir-parametros` | `colores_riesgo`, parámetros de ventana y umbrales |
| Maestro geográfico | `descargar-divipola`, `limpiar-divipola` | `divipola_maestro` (`codigo_municipio` en texto de 5 dígitos) |
| Clima histórico IDEAM | `descargar-ideam-temp-precip`, `fig-lluvia-12-meses`, `asignar-ideam-1122` | `sf_tmax`, `sf_prec`, `mpios_sf` |
| Emergencias UNGRD | `descargar-ungrd-series`, `consolidar-3-fuentes`, `armar-base-multifuente` | `conteo_ungrd_mpio`, `base_multifuente_mpios` |
| Puntaje y K-Means | `fig-correlacion-3fuentes`, `fig-dist-puntaje`, `tbl-silueta-multifuente`, `ajustar-kmeans-final` | `componentes_z`, `eval_silueta`, `riesgo_municipal` |
| Visualización 3D | `fig-dispersion-3d`, `fig-dispersion-3d-estatico`, `fig-boxplots-clusters` | Cubo interactivo `plotly` e imagen fija `scatterplot3d` |
| Monitoreo `3σ` (30 días) | `calcular-umbrales-historicos`, `descargar-temp-reciente-57sv`, `aplicar-monitoreo-3sd`, `fig-escalamiento-3sd` | `estaciones_umbral_sf`, `alertas_3sd_tbl`, `escalados_top` |
| Mapas estáticos y dinámicos | `resumen-departamental`, `preparar-capas-mapas`, `fig-leaflet-dptos`, `preparar-poligonos-mpios-leaflet`, `fig-leaflet-mpios` | `resumen_departamental`, `dptos_coropletico_sf`, `mpios_poligonos_sf` |
| Sector CIIU y exportación | `descargar-clasificar-ciiu`, `exportar-excel-salida` | `catalogo_ciiu_502`, `tabla_excel_municipios` y los 4 archivos `.xlsx` |

## Parámetros editables

Todos los umbrales del modelo se concentran al inicio de `Cuaderno_Metodologia.qmd` en el bloque `definir-parametros`:

| Parámetro | Valor por defecto | Efecto en el modelo |
| :--- | :---: | :--- |
| `anio_inicio_ungrd` / `anio_fin_ungrd` | `2019L` / `2026L` | Ventana temporal filtrada en servidor (SoQL) sobre las tres bases de emergencias UNGRD |
| `ventana_monitoreo_dias` | `30L` | Días recientes hacia atrás desde la última observación disponible en `57sv-p2fu` |
| `umbral_silueta` | `0.50` | Coeficiente de silueta promedio mínimo exigido para aceptar la partición K-Means |
| `k_objetivo` | `4L` | Cantidad de niveles estructurales de riesgo (`Bajo`, `Medio`, `Alto` y `Muy Alto`) |
| `umbral_desv_std` | `3.0` | Número de desviaciones estándar sobre la media anual histórica para disparar `alerta_3sd` |
| `semilla_kmeans` | `2026L` | Semilla aleatoria fija para garantizar resultados idénticos al reejecutar K-Means |

## Archivos de salida en `salida/`

Cada tabla se exporta en un libro de Excel independiente con una sola hoja, formato de tabla nativa y autofiltros activados (`openxlsx::write.xlsx(..., asTable = TRUE)`):

| Archivo | Filas | Columnas principales y propósito |
| :--- | :---: | :--- |
| `salida/riesgo_municipal_el_nino.xlsx` | 1.122 | `codigo_municipio` (5 dígitos), `nombre_municipio`, `codigo_departamento` (2 dígitos), `nombre_departamento`, las 3 variables base, `puntaje_riesgo` (`0` a `100`), `riesgo_estructural`, `umbral_3sd_c`, `temp_reciente_c`, `z_anomalia_actual`, `alerta_3sd` y `riesgo_monitoreado`. Llave directa para cruzar por municipio con una cartera bancaria. |
| `salida/alertas_3sigma_recientes.xlsx` | Variable | Subconjunto filtrado de los municipios con `alerta_3sd == "Sí"` en la ventana reciente de 30 días, ordenados por mayor anomalía térmica. |
| `salida/resumen_departamental_el_nino.xlsx` | 33 | Conteo municipal en cada uno de los cuatro niveles de riesgo, alertas `+3σ` activas, porcentaje de municipios en `Alto` y `Muy Alto` y puntaje promedio por departamento. |
| `salida/catalogo_ciiu_agricola_502.xlsx` | 502 | `ciiu_4d` (4 dígitos), `descripcion_clase`, `seccion` y `es_sector_agricola` (`TRUE` en las 61 clases de producción primaria, primera transformación agroindustrial, insumos, maquinaria, comercio agro primario y veterinaria). Llave para cruzar la actividad económica de cada cliente. |

## Despliegue continuo en Posit Connect Cloud

El repositorio incluye `manifest.json` en la raíz con las dependencias de paquetes de R, el documento primario (`Cuaderno_Metodologia.qmd`) y los recursos gráficos (`img/coeficiente_silueta.jpg`). Al vincular el repositorio público en Posit Connect Cloud (`Publish` -> `Quarto` -> `juanjo-edm/focalizacion-fenomeno-el-nino`, rama `main`, con `Automatically publish on push` activo), cada `git push origin main` vuelve a ejecutar y publicar el cuaderno automáticamente.

Si en una modificación futura agregas nuevas librerías de R o nuevos archivos locales de imagen, actualiza el manifiesto antes de hacer `commit` y `push`:

```r
rsconnect::writeManifest(
  appPrimaryDoc = "Cuaderno_Metodologia.qmd",
  appFiles = c("Cuaderno_Metodologia.qmd", "img/coeficiente_silueta.jpg")
)
```
