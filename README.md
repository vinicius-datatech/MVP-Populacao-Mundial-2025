# 🌍 MVP – Análise Exploratória da População Mundial em 2025

**Projeto acadêmico | Pós-Graduação em Ciência de Dados e Analytics – PUC-Rio**

## 📌 Sobre o projeto

Este projeto tem como objetivo desenvolver uma análise exploratória de dados sobre a população mundial em 2025, considerando os dez países mais populosos do mundo.

O trabalho faz parte do MVP de **Análise de Dados e Boas Práticas**, da Pós-Graduação em Ciência de Dados e Analytics da PUC-Rio.

A proposta é aplicar conceitos fundamentais de análise de dados, utilizando Python para organizar, explorar, analisar e visualizar informações demográficas.

O projeto foi desenvolvido em nível introdutório, priorizando a compreensão dos dados, a aplicação de boas práticas e a interpretação dos resultados.

## 🎯 Objetivos

- Identificar os dez países mais populosos do mundo em 2025.
- Comparar a população dos países selecionados.
- Analisar a participação percentual de cada país no conjunto estudado.
- Identificar a quantidade de países por continente.
- Comparar a população total dos países selecionados por continente.
- Aplicar técnicas básicas de estatística descritiva e visualização de dados.

## ❓ Perguntas da análise

**H1 – Ranking populacional:** quais são os dez países mais populosos do mundo em 2025 e qual é a diferença populacional entre o primeiro e o décimo colocado?

**H2 – Distribuição continental:** qual continente concentra a maior quantidade de países entre os dez mais populosos e qual é sua participação na população total desse grupo?

## 📊 Fonte dos dados

Os dados utilizados têm como referência a publicação:

**United Nations – Department of Economic and Social Affairs (UN DESA), Population Division.**

*World Population Prospects 2024 (WPP 2024).*

- **Arquivo:** `WPP2024_Demographic_Indicators_Medium.csv`
- **Indicador:** `TPopulation1July`
- **Ano de referência:** 2025
- **Variante de projeção:** Medium
- **Data de referência populacional:** 1º de julho de 2025.

**Links oficiais:**

- [World Population Prospects – ONU](https://population.un.org/wpp/)
- [Arquivo de indicadores demográficos – WPP 2024](https://population.un.org/wpp/assets/Excel%20Files/1_Indicator%20(Standard)/CSV_FILES/WPP2024_Demographic_Indicators_Medium.csv.gz)

Os valores do indicador original são expressos em milhares de habitantes. Para a análise, são convertidos em habitantes por meio da multiplicação por 1.000.

## 🛠️ Tecnologias e ferramentas

| Tecnologia | Aplicação |
|---|---|
| Python | Linguagem utilizada na análise |
| Pandas | Manipulação e organização dos dados |
| NumPy | Operações numéricas |
| Matplotlib | Construção de gráficos |
| Seaborn | Apoio à visualização de dados |
| Google Colab | Ambiente de desenvolvimento |
| GitHub | Versionamento e documentação do projeto |

## 🔎 Etapas do projeto

O desenvolvimento foi organizado nas seguintes etapas:

1. **Definição do problema:** delimitação do tema e elaboração das perguntas da análise.
2. **Obtenção dos dados:** identificação e acesso à fonte oficial da ONU.
3. **Entendimento dos dados:** análise da estrutura, das variáveis, dos tipos de dados e dos valores ausentes.
4. **Preparação dos dados:** seleção do ano de 2025, da variante Medium e dos dez países mais populosos.
5. **Análise exploratória:** aplicação de estatísticas descritivas e análise das distribuições.
6. **Visualização:** elaboração de gráficos comparativos e análises por continente.
7. **Interpretação:** avaliação dos resultados em relação às perguntas e hipóteses do projeto.

## 📈 Visualizações propostas

O projeto contempla quatro visualizações principais:

| Figura | Descrição |
|---|---|
| 1 | Ranking dos dez países mais populosos em 2025 |
| 2 | Participação percentual de cada país na população total do grupo |
| 3 | Quantidade de países por continente |
| 4 | População total por continente entre os países selecionados |

As visualizações são desenvolvidas com Python e Matplotlib.

## 📁 Estrutura sugerida do repositório

```text
MVP-Populacao-Mundial-2025/
│
├── README.md
│
├── data/
│   └── populacao_top10_2025_preparado.csv (Arquivo do Google Colab)
│   └── WPP2024_Demographic_Indicators_Medium.csv (Dataset da ONU)
│
├── notebooks/
│   └── MVP_Populacao_Mundial_2025.ipynb
│
└── imagens/
    ├── figura_1_ranking.png
    ├── figura_2_participacao.png
    ├── figura_3_continentes.png
    └── figura_4_populacao_continentes.png
```

*Estrutura sugerida: os diretórios e arquivos devem corresponder aos que forem efetivamente publicados no repositório.*

## ▶️ Como executar o projeto

1. Acesse o notebook disponibilizado neste repositório.
2. Abra o arquivo no Google Colab.
3. Faça o upload do dataset CSV na sessão do ambiente.
4. Execute as células do notebook na ordem apresentada.
5. Observe as tabelas, estatísticas descritivas e visualizações geradas.

**Bibliotecas utilizadas:**

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
```

## ⚠️ Limitações da análise

- O estudo considera somente os dez países mais populosos selecionados para o ano de 2025.
- Os dados correspondem às projeções demográficas da ONU, revisão WPP 2024, variante Medium, e não a uma contagem definitiva da população.
- A análise é descritiva e exploratória, não tendo como objetivo realizar previsões populacionais.
- A comparação por continente considera exclusivamente os países incluídos na amostra.
- A classificação continental deve seguir o critério geográfico adotado na preparação dos dados, considerando a condição transcontinental de alguns países.

## 🎓 Contexto acadêmico

Projeto desenvolvido como atividade prática da Pós-Graduação em Ciência de Dados e Analytics da **PUC-Rio**, com foco na aplicação de fundamentos de análise exploratória de dados e boas práticas.

## 👨‍💻 Autor

**Vinícius Araújo Moraes da Silva**

Estudante de Pós-Graduação em Ciência de Dados e Analytics – PUC-Rio.

Interesses profissionais: Análise de Dados, Ciência de Dados, Engenharia de Dados, Python, SQL, Power BI e Machine Learning.

- [LinkedIn](https://linkedin.com/in/vinicius-araujo-moraes-ti/)
- [GitHub](https://github.com/vinicius-datatech)

---

**Projeto acadêmico desenvolvido para fins educacionais e de aprendizado em Ciência de Dados.**
