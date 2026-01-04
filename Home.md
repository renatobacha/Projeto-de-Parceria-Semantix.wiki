Welcome to the Projeto-de-Parceria-Semantix wiki!
# 📊 Projeto de Parceria – Semantix

## Análise de Engajamento de Vídeos no YouTube

---

## 📌 Objetivo do Projeto

Este projeto tem como objetivo analisar dados públicos do YouTube para identificar quais fatores influenciam o sucesso e o engajamento de vídeos que atingem a aba **Trending** da plataforma. A partir da análise de dados, buscamos gerar **insights acionáveis** para criadores de conteúdo, empresas e times de marketing digital.

O projeto segue todas as etapas de um pipeline profissional de dados, alinhado ao briefing do **Projeto de Parceria Semantix**.

---

## 🧠 1. Problema de Negócio

Apesar do alto volume de vídeos publicados diariamente no YouTube, apenas uma pequena parcela alcança grande visibilidade e engajamento. Criadores e empresas frequentemente tomam decisões estratégicas baseadas em intuição, sem embasamento analítico sobre quais fatores realmente impactam:

* Visualizações
* Curtidas
* Comentários
* Popularidade geral

A ausência de uma análise estruturada pode resultar em baixo ROI, estratégias ineficientes e desperdício de recursos.

### Como os dados ajudam?

A análise de dados permite identificar padrões, correlações e tendências que auxiliam na tomada de decisão baseada em evidências, reduzindo riscos e aumentando a eficiência das estratégias de conteúdo.

---

## 🗂️ 2. Fontes de Dados

### Dataset Principal

**YouTube Trending Videos Dataset (Kaggle)**

**Descrição:**
Base de dados contendo informações de vídeos que entraram na aba “Trending” do YouTube em diferentes países.

**Tipo de dados:**

* Estruturados (CSV)

**Principais atributos:**

* video_id
* title
* channel_title
* category_id
* publish_time
* trending_date
* views
* likes
* dislikes
* comment_count

**Método de coleta:**

* Download direto (arquivo CSV)
* Dados públicos e não confidenciais

---

## 🧪 3. Análise Exploratória de Dados (EDA)

### Ferramentas utilizadas

* Python (Pandas, Matplotlib, Seaborn)
* PySpark
* SQL
* Google Planilhas

### Etapas executadas

* Limpeza e pré-processamento dos dados
* Conversão de tipos de dados (datas e métricas)
* Análise descritiva das variáveis
* Identificação de padrões e correlações
* Segmentação por categorias e métricas de engajamento

---

## 📈 4. Principais Insights (Resumo)

*(Os insights detalhados estão documentados nos notebooks)*

* Determinadas categorias concentram maior engajamento médio
* Existe forte correlação entre número de likes e visualizações
* Comentários são um bom indicador de engajamento ativo
* Vídeos trending seguem padrões temporais específicos

---

## 📊 5. Visualização de Dados

As visualizações foram desenvolvidas no **Looker Studio**, permitindo uma análise intuitiva e interativa dos resultados.

### Dashboards incluem:

* Visão geral de engajamento
* Ranking de categorias
* Correlação entre métricas
* Evolução temporal de vídeos trending

---

## 📁 Estrutura do Repositório

```
├── data
│   └── raw
│   └── processed
├── notebooks
│   └── eda_youtube.ipynb
├── scripts
│   └── tratamento_pyspark.py
├── dashboard
│   └── link_looker_studio.md
├── docs
│   └── relatorio_insights.pdf
└── README.md
```

---

## ✅ Conclusão

Este projeto demonstra como a análise de dados pode transformar dados brutos em insights estratégicos, apoiando decisões mais assertivas no contexto de marketing digital e criação de conteúdo.

A abordagem adotada está alinhada às melhores práticas de engenharia e análise de dados, refletindo o propósito da Semantix em gerar valor por meio de dados.

---

## 🚀 Próximos Passos

* Evoluir para modelos preditivos de engajamento
* Incorporar dados de outras plataformas digitais
* Automatizar pipelines de ingestão e atualização
