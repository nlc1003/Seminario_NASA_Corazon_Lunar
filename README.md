# Impacto del estrés térmico ambiental en la incidencia cardiovascular aguda: Un análisis con datos de reanálisis NASA/POWER

**Autores:** Nayara López de Armentia, Aurora Real y Álex Sanz  
**Asignatura:** Fuentes de Datos Biomédicos y Web Semántica  
**Grado:** Ingeniería de la Salud (Universidad de Burgos)

## Introducción
Este proyecto explora la relación entre el perfil térmico ambiental y las tasas brutas de altas hospitalarias por infarto agudo de miocardio (IAM, CIE-10-MC I21-I22) en cuatro provincias españolas de clima contrastado durante 2024. Para ello se integran registros públicos del Instituto Nacional de Estadística (INE) con series climáticas diarias del proyecto NASA/POWER (reanálisis MERRA-2), incorporando además la fase lunar como variable de control sin relación causal plausible.

**Objetivo general:** Explorar si existe relación entre el perfil térmico de cuatro provincias españolas de clima contrastado y su tasa bruta de altas hospitalarias por infarto agudo de miocardio (IAM), incluyendo la fase lunar como variable de control sin relación causal plausible.

**Objetivos específicos:**
1. **Contraste geográfico y climático:** Comparar la tasa bruta de altas hospitalarias por IAM (por 100.000 habitantes) en cuatro provincias de clima contrastado: **Burgos** (continental frío), **A Coruña** (oceánico húmedo), **Sevilla** (mediterráneo cálido) y **Las Palmas** (subtropical estable).
2. **Integración de fuentes heterogéneas:** Combinar ficheros CSV epidemiológicos y demográficos del INE con series diarias en formato GeoJSON de NASA/POWER.
3. **Evaluación del perfil térmico:** Describir indicadores diarios de temperatura media (`T2M`), mínima (`T2M_MIN`), caída máxima interdiaria y días con cambios bruscos ($|\Delta T| \ge 3\text{ }^\circ\text{C}$), así como su estratificación por sexo y distribución espacial.
4. **Variable de control:** Incorporar el cálculo de la fase lunar mediante el paquete `lunar` de R para comprobar que los indicadores térmicos diarios no presentan patrones sistemáticos frente a una variable arbitraria.

## Resultados principales

El análisis exploratorio de 2024 en las cuatro provincias de contraste climático muestra las siguientes claves:

| Provincia | Perfil climático | Temp. media (°C) | Tasa bruta IAM (por 100.000 hab.) | Días con choque brusco (\|ΔT\| ≥ 3 °C) |
| :--- | :--- | :---: | :---: | :---: |
| **A Coruña** *(ref. Santiago)* | Oceánico húmedo | 12,65 | 149,09 | 13 |
| **Las Palmas** | Subtropical estable | 20,11 | 139,29 | 0 |
| **Sevilla** | Mediterráneo cálido | 17,36 | 119,93 | 19 |
| **Burgos** | Continental frío (918 m) | 9,85 | 115,39 | 39 |

* **Sin gradiente térmico claro:** la hipótesis de partida no se confirma con este diseño. Burgos, la provincia más fría y la que más días de cambio térmico brusco acumula (39 días frente a 0 en Las Palmas), presenta la tasa bruta más baja, mientras que A Coruña y Las Palmas registran las más altas. Esto refleja limitaciones propias del diseño ecológico ($n = 4$), el desajuste temporal (194 días de clima frente a altas anuales) y el uso de tasas brutas sin estandarizar por edad.
* **Brecha consistente por sexo:** constituye el patrón más sólido de todo el análisis; en las cuatro provincias, la tasa bruta de altas por IAM en hombres es entre **2 y 3,5 veces** superior a la de las mujeres.
* **Variable de control (fase lunar):** el choque térmico medio diario se mantiene prácticamente estable entre fases lunares dentro de cada provincia (1,60–2,02 °C en Burgos; 1,05–1,68 °C en A Coruña; 0,20–0,44 °C en Las Palmas; 1,27–1,69 °C en Sevilla), con variaciones mínimas atribuibles al azar muestral.

### Visualizaciones destacadas

#### Tasa bruta de IAM según perfil térmico
![Tasa bruta de altas por IAM según perfil térmico](OUTPUT/grafico_1_tasa_clima.png)

#### Estratificación por sexo
![Tasa de altas hospitalarias por IAM según sexo](OUTPUT/grafico_2_tasa_sexo.png)

#### Distribución espacial provincial
![Distribución espacial de la tasa de IAM](OUTPUT/grafico_6_mapa_espacial.png)

## Estructura del repositorio
El proyecto sigue un flujo de trabajo reproducible en RStudio mediante rutas relativas:

* `INPUT/DATA/`: Bases de datos originales en crudo:
  * `infartos_españa.csv`: Altas hospitalarias por infarto agudo de miocardio del INE (2024).
  * `poblacion_provincias.csv`: Cifras oficiales de población del INE a 1 de julio de 2024 por provincia y sexo.
  * `temperaturas_*.json`: Series diarias de temperatura media (`T2M`) y mínima (`T2M_MIN`) en formato GeoJSON de NASA/POWER (enero–julio de 2024) para Burgos, Santiago de Compostela (A Coruña), Sevilla y Las Palmas.
* `OUTPUT/`: Tablas integradas (`estudio_integrado_infartos_nasa.csv`), entorno guardado (`datos_seminario.RData`) y gráficas exportadas en PNG.
* `Seminario_NASA_Corazon.Rproj`: Archivo de proyecto de RStudio para garantizar la reproducibilidad con rutas relativas.
* `Seminario_NASA.Rmd`: Documento principal en R Markdown con el código completo (`tidyverse`, `jsonlite`, `lunar`, `DT`, `plotly`, `sf` y `mapSpain`), resultados, conclusiones y limitaciones.
* `Seminario_NASA.html`: Informe final renderizado en formato interactivo.
* `styles.css` y `FondoSeminario.jpg`: Hoja de estilos e imagen de fondo utilizadas en el diseño del informe HTML.

## Cómo reproducir el análisis
1. Abrir el proyecto desde `Seminario_NASA_Corazon.Rproj` en RStudio.
2. Para visualizar el informe directamente, abrir `Seminario_NASA.html` en cualquier navegador.
3. Para regenerarlo desde cero, asegurarse de tener instalados los paquetes `tidyverse`, `jsonlite`, `lunar`, `DT`, `plotly`, `sf` y `mapSpain`, abrir `Seminario_NASA.Rmd` y ejecutar **Knit**.
