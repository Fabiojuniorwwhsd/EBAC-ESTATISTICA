# Análise Exploratória (EDA) — Ecommerce

Este repositório contém uma análise exploratória de dados (EDA) baseada no arquivo **ecommerce_estatistica.csv**, com visualizações e interpretações conforme solicitado na atividade.

## 🎯 Objetivo
Explorar o dataset e gerar gráficos para compreender:
- Distribuição de variáveis numéricas (Preço, Desconto, Nota, Avaliações)
- Relações entre variáveis (ex.: Avaliações × Vendas)
- Padrões por categorias (Marca, Material, Temporada)

## 📁 Estrutura do repositório
```
.
├── Analise_Ecommerce_Estatistica.ipynb
├── data/
│   ├── ecommerce_estatistica.csv
│   └── README.md
├── .gitignore
└── README.md
```

## 📊 Gráficos incluídos no notebook
- **Histograma** (distribuição do Preço)
- **Dispersão** (Preço vs Nota)
- **Mapa de calor** (correlação entre variáveis numéricas)
- **Gráfico de barras** (Top 10 Marcas por quantidade de itens)
- **Gráfico de pizza** (Top 5 Materiais + Outros)
- **Gráfico de densidade (KDE)** (distribuição do Preço)
- **Gráfico de regressão** (Avaliações vs Qtd_Vendidos_Cod)

## ▶️ Como executar
1. Tenha **Python 3.10+** instalado (ou Anaconda).
2. Instale dependências principais:
   ```bash
   pip install pandas numpy matplotlib seaborn
   ```
3. Abra o notebook:
   ```bash
   jupyter notebook
   ```
4. Execute as células em **Analise_Ecommerce_Estatistica.ipynb**.

## 📝 Observações
- O notebook tenta usar `seaborn` para visualizações mais ricas. Se não estiver disponível, utiliza `matplotlib` como alternativa quando possível.
- O dataset original está em `data/ecommerce_estatistica.csv`.

## 👤 Autor
Fabio Eduardo de Jesus Junior
