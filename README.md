# Análise Climática e Pluviométrica — 2025

Projeto em Python desenvolvido no Google Colab para processar planilhas climáticas referentes a **2025** e gerar visualizações estáticas e interativas sobre temperatura e precipitação.

## Sobre o Projeto

O notebook lê dados de temperatura na cidade de **São Paulo (capital)**, índice pluvial ao longo de **2025** e dados de chuva acumulada por estado do Brasil, transformando essas informações em gráficos para facilitar a leitura de tendências e comparações:

- **Precipitação mensal:** volume de chuva ao longo dos meses de 2025.
- **Variação de temperatura:** comportamento térmico durante o período analisado.
- **Dispersão de temperatura mínima vs. máxima por mês:** relação entre mínimas e máximas mensais.
- **Chuva acumulada por estado do Brasil (interativo):** visualização interativa para explorar o acumulado por UF.
- **Chuva acumulada por estado do Brasil (barras):** comparação direta dos mesmos dados em gráfico de barras.

## Tecnologias Utilizadas

- **Python** (Google Colab)
- **pandas** — leitura, limpeza e manipulação das planilhas
- **NumPy** — operações numéricas e tratamento de arrays/valores
- **Matplotlib (`matplotlib.pyplot`)** — gráficos estáticos de precipitação, variação e dispersão térmica
- **Plotly Express (`plotly.express`)** — gráficos interativos e comparativos de chuva por estado

## Como Executar

1. Abra o notebook (`.ipynb`) no **Google Colab** ou no ambiente Python de sua preferência.
2. Garanta que as bibliotecas necessárias estejam instaladas:
   ```bash
   pip install pandas numpy matplotlib plotly
