[← Back to portfolio](../../README.en.md)

# Public Servant Travel Spending: Transparency Portal

`Data Analysis` `ETL` `Open Data`

Exploratory Data Analysis (EDA) of travel expenses for Brazilian federal civil servants sourced from the Federal Government Transparency Portal, uncovering insights on travel patterns, highest-spending agencies, top destinations, and temporal trends.

[📓 View Notebook on GitHub](https://github.com/fhaelmarinho/analise_de_dados-portal_da_transparencia/blob/main/Governo%20Federal%20-%20Analise%20Dados%20de%20Viagem.ipynb)

| | |
|---|---|
| **Source** | Transparency Portal (Gov.br) |
| **Period** | 2024 (consolidated) · CSV |
| **Stack** | Python, Pandas & Matplotlib |
| **Environment** | Jupyter Notebook (EDA) |

![Visualization of Federal Government public travel and per diem expense analysis](../../asset/img/project-04.jpg)

## 01. Project description

This project consolidates an exploratory analysis of open datasets on official Federal Government travel. The main goal is to turn raw per diem and ticket records into clear analytical views of budget distribution, agency demand, and patterns over time.

- **Agencies:** identification of superior and requesting agencies with the largest volume of funds committed to per diems and airfare, revealing where expenses concentrate.
- **Destinations & reasons:** most frequent destinations and classification of trip purposes, such as official missions, inspections, and training programs.
- **Timeline:** monthly trends and seasonality during 2024, supporting the analysis of demand peaks and historical behavior.

## 02. Data sources

Raw data was extracted directly from the Transparency Portal in CSV format, covering the consolidated year of 2024 and structured around key columns for financial and organizational cross-analysis.

- **Origin & scope:** official CSV dataset · analyzed period 2024 · standardization of encoding, numeric types, and dates.
- **Key attributes:** superior agency name (e.g., Ministry of Economy) · requesting agency name · per diem amount, ticket amount, and total value · trip purpose (e.g., official mission, training).

## 03. Methods & tools

| Track | Details |
|---|---|
| **Environment & language** | Python & Jupyter Notebook · iterative, documented development · reproducible scripts for dataset ingestion and inspection · full version-controlled notebook on GitHub |
| **Libraries** | pandas (manipulation, transformation, tabulation) · matplotlib and seaborn (comparative charts, clear reading of distributions and rankings) |
| **Processing** | Cleaning of missing values and duplicates · filtering by time period and agency · statistical aggregations (sums, averages, counts) |

## Repository & code

📓 [**Access the full Jupyter Notebook**](https://github.com/fhaelmarinho/analise_de_dados-portal_da_transparencia/blob/main/Governo%20Federal%20-%20Analise%20Dados%20de%20Viagem.ipynb): review every step of data cleaning, transformation, aggregations, and charts.

---

[← View all projects](../../README.en.md#-selected-work) · [Send email](mailto:fhaelmarinho@gmail.com)
