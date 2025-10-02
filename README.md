---
title: Bases de Datos
slug: bases-de-datos
date: 2025-10-02
tags:
  - bases de datos
  - powerbi
---

# Bases de Datos
## Introducción
A continuación se presentan repositorios abiertos (sitios de datos abiertos y el UCI Machine Learning Repository) que contienen algunos conjuntos de datos para cada énfasis. Para cada conjunto se incluye un enlace a la base (CSV/Excel/Texto), el diccionario de datos o tabla de variables y una breve descripción del contenido y de la utilidad en Power BI.

### Énfasis 1 – Matemáticas e Ingenierías
Estos conjuntos de datos proceden del **UCI Machine Learning Repository** y abarcan problemas de regresión o clasificación utilizados en ingeniería y ciencias aplicadas. Las páginas de cada conjunto muestran una **tabla de variables** que hace las veces de diccionario de datos, indicando nombres de las columnas, tipo de variable, descripción y unidades.

| Conjunto de datos                       | Descripción breve                                                     | Formato(s)          | Descarga                                                                                                                               | Diccionario / Metadatos                                                                                                                              |
| --------------------------------------- | --------------------------------------------------------------------- | ------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| UCI — Energy Efficiency                 | Parámetros de edificios para predecir **Heating/Cooling Load**.       | XLSX (en ZIP)       | [Página del dataset](https://archive.ics.uci.edu/dataset/242/energy+efficiency)                                                        | La página incluye **Variables Table**. ([UCI Machine Learning Repository][1])                                                                        |
| UCI — Combined Cycle Power Plant (CCPP) | Medidas ambientales y potencia neta de una planta de ciclo combinado. | XLSX / ODS          | [Página del dataset](https://archive.ics.uci.edu/dataset/294/combined%2Bcycle%2Bpower%2Bplant) (incluye Folds5x2_pp.xlsx)              | Variables y README en la página. ([UCI Machine Learning Repository][2])                                                                              |
| UCI — Concrete Compressive Strength     | Mezclas de concreto para predecir **resistencia a compresión**.       | XLS                 | **Descarga directa**: [`Concrete_Data.xls`](https://archive.ics.uci.edu/ml/machine-learning-databases/concrete/compressive/Concrete_Data.xls?utm_source=chatgpt.com)                                                                                              | [Página UCI](https://archive.ics.uci.edu/dataset/165/concrete+compressive+strength) (atributos y descripción) ([UCI Machine Learning Repository][3]) |
| UCI — Air Quality                       | Serie horaria de sensores de calidad de aire (Italia).                | CSV / XLSX (en ZIP) | [Página de archivos (ZIP)](https://archive-beta.ics.uci.edu/dataset/360/air%2Bquality/files)                                           | Descripción en UCI. ([UCI Machine Learning Repository][4])                                                                                           |
| UCI — Wine Quality (Red & White)        | Propiedades físico-químicas para modelar la **calidad del vino**.     | CSV                 | [Página del dataset](https://archive.ics.uci.edu/dataset/186/wine%2Bquality) (incluye `winequality-red.csv` y `winequality-white.csv`) | `winequality.names` como diccionario. ([UCI Machine Learning Repository][5])                                                                         |

[1]: https://archive.ics.uci.edu/ml/datasets/energy%2Befficiency "UCI Machine Learning Repository"
[2]: https://archive.ics.uci.edu/dataset/294/combined%2Bcycle%2Bpower%2Bplant "UCI Machine Learning Repository"
[3]: https://archive.ics.uci.edu/ml/machine-learning-databases/concrete/compressive/Concrete_Data.xls?utm_source=chatgpt.com "Sheet1"
[4]: https://archive-beta.ics.uci.edu/dataset/360/air%2Bquality/files "Air Quality - UCI Machine Learning Repository"
[5]: https://archive.ics.uci.edu/dataset/186/wine%2Bquality "UCI Machine Learning Repository"

### Énfasis 2 — Humanidades · Derecho
Las siguientes fuentes corresponden a datos legales y de seguridad pública. Los portales municipales utilizan el sistema **Socrata**, donde cada conjunto presenta un **diccionario de datos** o archivo de data dictionary.

| Conjunto de datos                                     | Descripción breve                                          | Formato(s)         | Descarga                                                                                                                                                                                                      | Diccionario / Metadatos                                                                       |
| ----------------------------------------------------- | ---------------------------------------------------------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| UNODC — Homicide Rate / Victims                       | Tasas y víctimas de **homicidio** por país/serie temporal. | CSV                | Portal UNODC: [Homicide rate](https://dataunodc.un.org/content/data/homicide/homicide-rate) · Alternativa CSV: [HDX UNODC Global Homicide](https://data.humdata.org/dataset/unodc-global-homicide-statistics) | Fichas y notas metodológicas en el portal. ([dataUNODC][1])                                   |
| Eurostat — Cultural Employment                        | Empleo cultural por actividad/sexo/región.                 | **SDMX-CSV** / TSV | [Dataset “cultural employment”](https://data.europa.eu/data/datasets/btt7ms3es7zleereper0uq?locale=en) (opción SDMX-CSV)                                                                                      | Artículo metodológico “Statistics Explained”. ([European Data Portal][3])                     |
| World Justice Project — Rule of Law Index (Histórico) | Índice de **Estado de Derecho** por país y factor.         | XLSX               | **Descarga directa**: [Historical Data 2023 (XLSX)](https://worldjusticeproject.org/rule-of-law-index/downloads/2023_wjp_rule_of_law_index_HISTORICAL_DATA.xlsx)                                              | Tabla de **variables** (documento PDF). ([World Justice Project][5])                          |

[1]: https://dataunodc.un.org/content/data/homicide/homicide-rate?utm_source=chatgpt.com "Homicide rate | dataUNODC - the United Nations"
[2]: https://uis.unesco.org/bdds?utm_source=chatgpt.com "Bulk Data Download Service | UNESCO UIS"
[3]: https://data.europa.eu/data/datasets/btt7ms3es7zleereper0uq?locale=en&utm_source=chatgpt.com "Cultural employment by NACE Rev. 2 activity (2008-2026)"
[4]: https://openjustice.doj.ca.gov/exploration/crime-statistics/crime-statistics/arrests?utm_source=chatgpt.com "Arrests - Crime Statistics"
[5]: https://worldjusticeproject.org/rule-of-law-index/downloads/2023_wjp_rule_of_law_index_HISTORICAL_DATA.xlsx?utm_source=chatgpt.com "Introduction"

### Énfasis 3 – Matemáticas y Ciencias Económicas

Los siguientes conjuntos provienen del UCI ML Repository y contienen variables económicas y financieras. Todos incluyen **tablas de variables** que especifican el nombre, tipo y descripción de cada campo, lo cual es útil como diccionario de datos.

| Conjunto de datos                               | Descripción breve                                   | Formato(s)                    | Descarga                                                                                                                                                  | Diccionario / Metadatos                                              |
| ----------------------------------------------- | --------------------------------------------------- | ----------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| World Bank — World Development Indicators (WDI) | Indicadores macro y sociales globales.              | CSV / TXT / XLSX              | **Bulk download & DataBank**: [WDI Home](https://wdi.worldbank.org/) / [DataBank WDI](https://databank.worldbank.org/source/world-development-indicators) | **Metadata Glossary** por serie. ([World Development Indicators][1]) |
| IMF — World Economic Outlook (WEO) 2025         | Proyecciones y series macro (PIB, inflación, etc.). | CSV / XLSX                    | [WEO Database — April 2025](https://www.imf.org/en/Publications/WEO/weo-database/2025/april)                                                              | Página general de bases del FMI. ([IMF][2])                          |
| OECD — Income Distribution Database (IDD)       | Desigualdad, pobreza, percentiles de ingreso.       | CSV (vía explorador/SDMX-CSV) | **Portal IDD** (descargas y documentación): [OECD IDD](https://www.oecd.org/en/data/datasets/income-and-wealth-distribution-database.html)                | Descripción del dataset y notas. ([OECD][3])                         |
| Our World in Data — Consumer Price Index (CPI)  | Índice de precios al consumidor (panel global).     | CSV                           | **Grapher CSV**: [`consumer-price-index`](https://ourworldindata.org/grapher/consumer-price-index) · Alternativa: **Inflation (annual %)**                | Metadatos en la página del gráfico. ([Our World in Data][4])         |
| Tableau — Superstore (Global Superstore 2016)   | Ventas minoristas ficticias; ideal para BI.         | XLSX                          | [Tableau Sample Data — “Superstore Sales”](https://public.tableau.com/app/learn/sample-data)                                                              | Descripción en la misma página. ([Tableau Public][5])                |

[1]: https://wdi.worldbank.org/?utm_source=chatgpt.com "WDI - Home - World Bank"
[2]: https://www.imf.org/en/Publications/WEO/weo-database/2025/april?utm_source=chatgpt.com "World Economic Outlook Database, April 2025"
[3]: https://www.oecd.org/en/data/datasets/income-and-wealth-distribution-database.html?utm_source=chatgpt.com "Income and wealth distribution databases"
[4]: https://ourworldindata.org/grapher/consumer-price-index?utm_source=chatgpt.com "Consumer price index"
[5]: https://public.tableau.com/app/learn/sample-data?utm_source=chatgpt.com "Sample Data"

### Énfasis 4 – Medicina

Los cinco conjuntos de datos médicos enumerados a continuación incluyen tablas o archivos que describen cada variable (diccionario de datos). Son adecuados para análisis en Power BI relacionados con diagnóstico o pronóstico clínico.

| Conjunto de datos                                    | Descripción breve                                            | Formato(s)               | Descarga                                                                                                                                            | Diccionario / Metadatos                                              |
| ---------------------------------------------------- | ------------------------------------------------------------ | ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| Our World in Data — COVID-19 Vaccinations            | Vacunación COVID-19 por país (dosis, % población).           | CSV                      | **Grapher CSV** (ej.): [`cumulative-covid-vaccinations`](https://ourworldindata.org/grapher/cumulative-covid-vaccinations) · Página del dataset     | Documentación técnica OWID. ([Our World in Data][1])                 |
| WHO — Life Expectancy (GHO)                          | **Esperanza de vida** y HALE por país.                       | CSV / XLSX (vía GHO/GHE) | Pág. indicador: [Life expectancy at birth](https://www.who.int/data/gho/data/indicators/indicator-details/GHO/life-expectancy-at-birth-%28years%29) | Tema “GHE: Life expectancy & HALE”. ([World Health Organization][2]) |
| WHO — Global Health Expenditure Database (GHED)      | **Gasto en salud** por país (2000–).                         | XLSX / CSV (ZIP)         | Portal GHED y **Documentation Centre** (descarga [“GHED all data”](https://archive.ics.uci.edu/ml/machine-learning-databases/concrete/compressive/Concrete_Data.xls?utm_source=chatgpt.com)).                                                                                  | Metodología y reportes GHED. ([WHO Apps][3])                         |
| CDC — BRFSS 2023                                     | Encuesta de **factores de riesgo** (salud pública, EE. UU.). | CSV                      | Página 2023: [**Survey Data & Codebook**][4]                                                                                                             | Codebook/Overview y guía de uso. ([CDC][4])                          |

[1]: https://ourworldindata.org/grapher/cumulative-covid-vaccinations?utm_source=chatgpt.com "Total COVID-19 vaccine doses administered"
[2]: https://www.who.int/data/gho/data/indicators/indicator-details/GHO/life-expectancy-at-birth-%28years%29?utm_source=chatgpt.com "Life expectancy at birth (years)"
[3]: https://apps.who.int/nha/database?utm_source=chatgpt.com "Global Health Expenditure Database"
[4]: https://www.cdc.gov/brfss/annual_data/annual_2023.html?utm_source=chatgpt.com "2023 BRFSS Survey Data and Documentation"
[5]: https://ci5.iarc.who.int/previous/download?utm_source=chatgpt.com "Downloads"
