# Predição de preços de diárias do Airbnb em São Paulo

Projeto final de SME0828 — Introdução à Ciência de Dados, ICMC-USP.

## Integrantes

- Ana Paula Wong Braga - 16853832
- Eduardo Mascarenhas Gomes - 16862850
- Felipe Ferrari Bernardi - 16925213
- Henry Hideki Goya - 11765387
- Vinicius de Morais Sousa Gonzalez - 16903897

## Pergunta e resultados

Até que ponto as características estruturais, geográficas e operacionais dos anúncios permitem prever o preço anunciado por noite em São Paulo? Modelos não lineares melhoram o MAE em relação aos lineares?

A análise usa 42.539 anúncios com 47 preditores e divide os dados por anfitrião. O MAE em reais é a métrica principal, acompanhado de RMSE e R². No teste com anfitriões inéditos, o **HistGradientBoosting otimizado (log1p, Config C)**, selecionado na validação, teve MAE de **R\$ 152,47**. O modelo linear selecionado (OLS + log) teve MAE de R\$ 167,38 e o baseline da mediana, de R\$ 208,10. O notebook 05 reúne os diagnósticos e as limitações. [Métricas de teste](results/metrics_05_teste.csv)

## Notebooks

1. [Preparação](notebooks/01_prepara%C3%A7%C3%A3o.ipynb) — limpeza, dicionário de variáveis e partições por anfitrião.
2. [Análise exploratória](notebooks/02_eda.ipynb) — distribuição dos preços e associações no treino.
3. [Modelos básicos](notebooks/03_modelos_basicos.ipynb) — baseline de mediana, OLS e Ridge.
4. [Modelos avançados](notebooks/04_modelos_avancados.ipynb) — Random Forest, HistGradientBoosting, ablação e ajuste de hiperparâmetros.
5. [Conclusões](notebooks/05_conclusoes.ipynb) — comparação final, avaliação no teste e limitações.

## Reprodução

Na raiz do projeto, use o uv para iniciar o JupyterLab com Python 3.14 e as dependências registradas em `uv.lock`. [Documentação do uv](https://docs.astral.sh/uv/)

```bash
uv run --locked --with jupyterlab jupyter lab
```

Abra os notebooks na pasta `notebooks/` e execute-os na ordem de 01 a 05, com o diretório de trabalho do kernel em `notebooks/`. A etapa 01 exporta os arquivos para `data/processed/` a partir desse diretório. A etapa 04 inclui buscas com validação cruzada e pode levar vários minutos. As saídas executadas já estão nos notebooks, e os CSVs e gráficos ficam em `results/`.

## Dados

A base original é do Inside Airbnb, coleta de São Paulo em 14 de setembro de 2026, sob licença CC BY 4.0. O arquivo bruto está em `data/raw/listings.csv.gz`. A pasta `data/processed/` contém a versão tratada pelo grupo, o dicionário de variáveis e os identificadores das partições de treino, validação e teste. [Fonte dos dados](https://insideairbnb.com/get-the-data/) · [Licença CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
