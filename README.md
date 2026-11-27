# 🦕 Além do `df.describe()`: Como um dinossauro prova que gráficos são indispensáveis

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Análise%20de%20Dados-150458?logo=pandas&logoColor=white)
![Status](https://img.shields.io/badge/Material-Palestra%20%26%20Prática-brightgreen)

Repositório oficial da palestra sobre o **[Datasaurus Dozen](https://jumpingrivers.github.io/datasauRus/)** — um estudo de caso clássico que demonstra por que confiar apenas em estatística descritiva (média, desvio padrão e correlação) pode levar a conclusões equivocadas e decisões erradas sem o apoio da visualização de dados.

---

## 🎯 O que você vai encontrar aqui

- **Por que `df.describe()` não basta:** Como conjuntos de dados com métricas estatísticas idênticas podem esconder padrões completamente distintos.
- **Prática guiada:** Exploração passo a passo dos subconjuntos do *Datasaurus Dozen* sem spoilers das formas antes de plotar os gráficos.
- **Estudo de caso aplicado (Monitoramento Ambiental):** Um desafio prático de limpeza, tratamento de nulos/duplicatas e análise visual inspirado no *Datasaurus Dozen* com dados simulados de estações meteorológicas.
- **Vocabulário Visual:** Guia de referência para escolher o gráfico adequado para cada tipo de relação nos dados.

---

## 📂 Estrutura do Repositório

```text
palestra_datasaurus/
├── apresentação.pdf                    # Slides da palestra
├── datasets.csv                        # Datasaurus Dozen com nomes mascarados (sem spoilers)
├── praticando.ipynb                    # Notebook acompanhando os exemplos dos slides
└── exercicios/
    ├── monitoramento_estacoes.csv      # Dataset sintético de pluviosidade e turbidez
    ├── exercicio.ipynb                 # Notebook de prática (EDA, limpeza e visualização)
    └── exercicio_corrigido.ipynb       # Gabarito comentado do exercício
```

## 🚀 Como executar os notebooks no Google Colab

Você não precisa instalar Python ou configurar nada no seu computador para testar os códigos. Basta clicar nos botões abaixo para abrir e executar cada notebook diretamente no navegador pelo **Google Colab**:

- [![Abrir Prática no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/verdinhx/palestra_datasaurus/blob/main/praticando.ipynb) — **Praticando (Slides)**
- [![Abrir Exercício no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/verdinhx/palestra_datasaurus/blob/main/exercicios/exercicio.ipynb) — **Exercício Proposto**
- [![Abrir Gabarito no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/verdinhx/palestra_datasaurus/blob/main/exercicios/exercicio_corrigido.ipynb) — **Exercício Corrigido**

> **Dica:** Ao abrir pelo Colab, vá em **Arquivo > Salvar uma cópia no Drive** caso queira editar o código e salvar suas próprias anotações.

## 📚 Referências & Leituras Recomendadas

### Referências
- [Documentação do método `describe` do Pandas](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.describe.html)
- Vocabulário visual: [site interativo](https://ft-interactive.github.io/visual-vocabulary/) e [repositório no GitHub](https://github.com/Financial-Times/chart-doctor/tree/main/visual-vocabulary)
- Pacote e documentação do [Datasaurus Dozen (`datasauRus`)](https://jumpingrivers.github.io/datasauRus/)

### Recomendação de leitura
- MATEJKA, Justin & FITZMAURICE, George. [*Same Stats, Different Graphs: Generating Datasets with Varied Appearance and Identical Statistics through Simulated Annealing*](https://www.research.autodesk.com/app/uploads/2023/03/same-stats-different-graphs.pdf_rec2hRjLLGgM7Cn2T.pdf). 2017.
