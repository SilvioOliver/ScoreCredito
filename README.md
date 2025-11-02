# 🧠 Modelo de Machine Learning para Previsão de Score de Crédito

Este projeto tem como objetivo **criar um modelo de Machine Learning** capaz de prever o **score de crédito** de clientes, a partir de variáveis socioeconômicas e financeiras.  
O trabalho cobre **todas as etapas do ciclo de modelagem preditiva**, desde a análise exploratória até a avaliação de desempenho do modelo.

---

## 📘 Etapas do Projeto

1. **Importação e exploração dos dados**  
   - Leitura do arquivo `dados_credito.xlsx` contendo 10.476 registros.  
   - Análise das variáveis categóricas e numéricas.  
   - Verificação de valores nulos e inconsistências.  

2. **Tratamento e preparação dos dados**  
   - Conversão de colunas com tipo incorreto (ex: `ULTIMO_SALARIO`).  
   - Criação de novas variáveis derivadas, como `FAIXA_ETARIA`.  
   - Normalização e padronização dos dados numéricos com `MinMaxScaler` e `StandardScaler`.  
   - Codificação de variáveis categóricas com `LabelEncoder`.

3. **Análise exploratória (EDA)**  
   - Distribuição das variáveis categóricas com `seaborn.countplot`.  
   - Análise das correlações entre variáveis.  
   - Avaliação de médias e padrões de score por faixa etária e características do cliente.

4. **Modelagem preditiva**  
   - Divisão dos dados em treino e teste com `train_test_split`.  
   - Treinamento de um modelo de regressão linear (`LinearRegression`).  
   - Avaliação do desempenho usando **R²** e **RMSE**.  
   - Comparação entre valores reais e previstos por meio de gráficos de dispersão.

5. **Visualização**  
   - Gráficos coloridos e organizados por categoria, facilitando a interpretação dos resultados.  
   - Paletas distintas para melhor diferenciação visual.

---

## 🧾 Estrutura dos Dados

| Tipo | Colunas |
|------|----------|
| Identificação | `CODIGO_CLIENTE`, `UF` |
| Demográficas | `IDADE`, `ESCOLARIDADE`, `ESTADO_CIVIL`, `QT_FILHOS`, `FAIXA_ETARIA` |
| Patrimoniais | `CASA_PROPRIA`, `QT_IMOVEIS`, `VL_IMOVEIS`, `QT_CARROS`, `VALOR_TABELA_CARROS` |
| Financeiras | `OUTRA_RENDA`, `OUTRA_RENDA_VALOR`, `ULTIMO_SALARIO` |
| Profissionais | `TEMPO_ULTIMO_EMPREGO_MESES`, `TRABALHANDO_ATUALMENTE` |
| Variável alvo | `SCORE` |

---

## ⚙️ Tecnologias Utilizadas

- **Python 3.12**
- **Bibliotecas:**
  - `pandas`, `numpy` — manipulação e limpeza de dados  
  - `seaborn`, `matplotlib` — visualização e gráficos  
  - `scikit-learn` — normalização, codificação e modelagem preditiva  
  - `jupyter notebook` — ambiente de experimentação e análise  

---

## 📈 Resultados Esperados

- Identificação de variáveis com maior impacto no **score de crédito**.  
- Criação de um modelo inicial de regressão com **boa explicabilidade**.  
- Base para evoluir o projeto para modelos mais robustos (ex: `RandomForestRegressor`, `MLPRegressor`, `XGBoost`).

---

## 🚀 Próximos Passos

- Implementar *pipelines* de pré-processamento e modelagem.  
- Avaliar novos algoritmos e ajustar hiperparâmetros.  
- Disponibilizar a predição via API (ex.: AWS Lambda + Terraform).  
- Criar dashboard interativo com `Streamlit` ou `Plotly Dash`.

---

## 🧑‍💻 Autor

**Silvio Oliver**  
Projeto de aprendizado em Machine Learning aplicado a dados financeiros e de crédito.  
💼 [LinkedIn](https://www.linkedin.com/in/silvio-oliver) • 📧 Contato: [silviojoliver@gmail.com]

