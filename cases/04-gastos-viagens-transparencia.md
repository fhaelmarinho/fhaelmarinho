[← Voltar para o portfólio](../README.md)

# Gastos com viagens de servidores públicos: Portal da Transparência

`Análise de Dados` `ETL` `Dados Abertos`

Análise exploratória de dados (EDA) dos gastos com viagens de servidores públicos federais disponibilizados pelo Portal da Transparência, extraindo insights sobre padrões de viagens, órgãos com maiores gastos, destinos mais frequentes e variações temporais.

[📓 Ver notebook no GitHub](https://github.com/fhaelmarinho/analise_de_dados-portal_da_transparencia/blob/main/Governo%20Federal%20-%20Analise%20Dados%20de%20Viagem.ipynb)

| | |
|---|---|
| **Fonte** | Portal da Transparência (Gov.br) |
| **Período** | 2024 (consolidado) · CSV |
| **Stack** | Python, Pandas & Matplotlib |
| **Ambiente** | Jupyter Notebook (EDA) |

![Análise de gastos públicos com viagens](../asset/img/project-04.jpg)

## 01. Descrição do projeto

Este projeto consolida uma análise exploratória sobre bases abertas de viagens a serviço do Governo Federal. O objetivo é transformar registros brutos de diárias e passagens em visões analíticas claras sobre distribuição orçamentária, demanda por órgãos e comportamento ao longo do tempo.

- **Órgãos:** identificação dos órgãos superiores e solicitantes com maior volume de recursos em diárias e passagens.
- **Destinos e motivos:** destinos mais frequentes e classificação das finalidades de deslocamento (missões oficiais, fiscalizações, capacitação).
- **Temporalidade:** evolução mensal e sazonalidade dos gastos em 2024, apoiando a leitura de picos de demanda.

## 02. Fontes de dados

Dados brutos extraídos diretamente do Portal da Transparência em CSV, contemplando o ano consolidado de 2024 e estruturados a partir das colunas estratégicas para cruzamento financeiro e organizacional.

- **Origem e recorte:** base oficial em CSV · período de 2024 · padronização de codificação, tipos numéricos e datas.
- **Atributos-chave:** nome do órgão superior · nome do órgão solicitante · valor de diárias, passagens e total · motivo da viagem.

## 03. Métodos e ferramentas

| Frente | Detalhes |
|---|---|
| **Ambiente & linguagem** | Python e Jupyter Notebook · desenvolvimento iterativo e documentado · scripts reproduzíveis · notebook versionado no GitHub |
| **Bibliotecas** | pandas (manipulação e tabulação) · matplotlib e seaborn (gráficos comparativos, distribuições e rankings) |
| **Processamento** | Tratamento de valores ausentes e duplicatas · filtros por período e órgão · agregações (somas, médias e contagens) |

## Repositório & código

📓 [**Acesse o Jupyter Notebook completo**](https://github.com/fhaelmarinho/analise_de_dados-portal_da_transparencia/blob/main/Governo%20Federal%20-%20Analise%20Dados%20de%20Viagem.ipynb)

---

[← Ver todos os projetos](../README.md#-trabalhos-selecionados) · [Enviar email](mailto:fhaelmarinho@gmail.com)
