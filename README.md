# Impacto del estrés térmico ambiental en la incidencia cardiovascular aguda: Un análisis con datos de reanálisis NASA/POWER

**Autores:** Nayara López de Armentia, Aurora Real y Álex Sanz  
**Asignatura:** Fuentes de Datos Biomédicos y Web Semántica  
**Grado:** Ingeniería de la Salud (Universidad de Burgos)

## Introducción
Este proyecto explora la relación entre el perfil térmico ambiental y las tasas brutas de altas hospitalarias por infarto agudo de miocardio (IAM, CIE-10-MC I21-I22) en cuatro provincias españolas de clima contrastado durante 2024. Para ello se integran registros públicos del Instituto Nacional de Estadística (INE) con series climáticas diarias del proyecto NASA/POWER (reanálisis MERRA-2), incorporando además la fase lunar como variable de control sin relación causal plausible.

**Objetivo general:** Explorar si existe relación entre el perfil térmico de cuatro provincias españolas de clima contrastado y su tasa bruta de altas hospitalarias por infarto agudo de miocardio (IAM), incluyendo la fase lunar como variable de control sin relación causal plausible.

**Objetivos específicos:**
## Objetivos específicos
1. **Contraste geográfico y climático:** Comparar la tasa bruta de altas hospitalarias por IAM (por 100.000 habitantes) en cuatro provincias de clima contrastado: **Burgos** (continental frío), **A Coruña** (oceánico húmedo), **Sevilla** (mediterráneo cálido) y **Las Palmas** (subtropical estable).
2. **Integración de fuentes heterogéneas:** Combinar ficheros CSV epidemiológicos y demográficos del INE con series diarias en formato GeoJSON de NASA/POWER.
3. **Evaluación del perfil térmico:** Describir indicadores diarios de temperatura media (`T2M`), mínima (`T2M_MIN`), caída máxima interdiaria y días con cambios bruscos ($|\Delta T| \ge 3\text{ }^\circ\text{C}$), así como su estratificación por sexo y distribución espacial.
4. **Variable de control:** Incorporar el cálculo de la fase lunar mediante el paquete `lunar` de R para comprobar que los indicadores térmicos diarios no presentan patrones sistemáticos frente a una variable arbitraria.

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
