# 💳 Detecção de Fraudes em Transações Financeiras com Machine Learning

Projeto de Machine Learning desenvolvido para identificar transações financeiras potencialmente fraudulentas em um conjunto de dados altamente desbalanceado.

O projeto explora diferentes algoritmos de classificação, técnicas de tratamento de desbalanceamento e métricas de avaliação adequadas ao contexto de detecção de fraudes. Ao final, os modelos são comparados e o modelo selecionado passa por um processo de ajuste do threshold de decisão.

## 📌 Objetivo

Desenvolver e avaliar modelos de Machine Learning capazes de identificar transações fraudulentas, considerando o forte desbalanceamento entre transações legítimas e fraudes.

O projeto busca:

- Analisar e preparar os dados para modelagem;
- Investigar o impacto do desbalanceamento das classes;
- Criar um modelo baseline utilizando Regressão Logística;
- Avaliar o impacto do Random Undersampling;
- Comparar diferentes algoritmos de classificação;
- Utilizar métricas adequadas para problemas desbalanceados;
- Selecionar o modelo com melhor equilíbrio entre Precision e Recall;
- Avaliar diferentes thresholds de classificação;
- Reduzir a ocorrência de falsos negativos sem aumentar excessivamente os falsos positivos.

## 📊 Dataset

O projeto utiliza o dataset público **Credit Card Fraud Detection**, composto por transações realizadas com cartões de crédito.

Devido a questões de confidencialidade, grande parte das variáveis foi previamente transformada por meio de PCA e está representada pelas features `V1` a `V28`.

As principais variáveis adicionais são:

- `Time`: tempo decorrido entre as transações;
- `Amount`: valor da transação;
- `Class`: variável alvo.

A variável `Class` possui duas categorias:

- `0`: transação legítima;
- `1`: transação fraudulenta.

O dataset apresenta um forte desbalanceamento entre as classes, característica comum em problemas reais de detecção de fraudes.

Os dados são carregados diretamente no notebook por meio de uma fonte pública, não sendo necessário armazenar o arquivo CSV no repositório.

## 🔎 Etapas do Projeto

O desenvolvimento foi organizado nas seguintes etapas:

1. Carregamento dos dados;
2. Análise exploratória;
3. Verificação de valores ausentes;
4. Análise da distribuição das classes;
5. Separação das variáveis preditoras e variável alvo;
6. Divisão dos dados em conjuntos de treino e teste;
7. Padronização das variáveis `Amount` e `Time`;
8. Criação de um modelo baseline;
9. Tratamento do desbalanceamento com Random Undersampling;
10. Treinamento de modelos baseados em árvores e boosting;
11. Avaliação e comparação dos modelos;
12. Análise das curvas ROC e Precision-Recall;
13. Seleção do modelo;
14. Ajuste do threshold de classificação;
15. Avaliação final.

## 🤖 Modelos Avaliados

Foram avaliadas quatro abordagens principais.

### Regressão Logística — Baseline

A Regressão Logística foi utilizada como modelo inicial de referência para avaliar o desempenho da classificação sem tratamento específico do desbalanceamento.

### Regressão Logística com Random Undersampling

Foi utilizada a técnica de Random Undersampling exclusivamente no conjunto de treinamento.

Essa abordagem reduz aleatoriamente o número de exemplos da classe majoritária, permitindo avaliar se o balanceamento aumenta a capacidade do modelo de identificar fraudes.

### Random Forest

O Random Forest foi utilizado como uma abordagem baseada em múltiplas árvores de decisão, capaz de capturar relações não lineares entre as variáveis.

### XGBoost

O XGBoost foi treinado utilizando o parâmetro `scale_pos_weight`, atribuindo maior peso à classe minoritária durante o treinamento para considerar o forte desbalanceamento dos dados.

## ⚖️ Tratamento do Desbalanceamento

Como transações fraudulentas representam uma pequena parcela do conjunto de dados, a acurácia isoladamente não é uma métrica suficiente para avaliar o desempenho dos modelos.

O projeto utiliza duas estratégias para lidar com esse cenário:

- Random Undersampling aplicado à Regressão Logística;
- Ajuste de peso da classe positiva com `scale_pos_weight` no XGBoost.

O conjunto de teste não passa por técnicas de balanceamento, preservando a distribuição original das classes para uma avaliação mais próxima do cenário real.

## 📏 Métricas de Avaliação

Os modelos foram avaliados utilizando:

- Precision;
- Recall;
- F1-score;
- ROC-AUC;
- Average Precision;
- Matriz de Confusão;
- Curva ROC;
- Curva Precision-Recall.

Em um problema de detecção de fraudes, existe um trade-off importante entre Precision e Recall.

Um Recall maior permite identificar uma proporção maior das fraudes existentes, enquanto uma Precision maior reduz a quantidade de transações legítimas classificadas incorretamente como fraudulentas.

## 📈 Comparação dos Modelos

| Modelo | Precision | Recall | F1-score | ROC-AUC | Average Precision |
|---|---:|---:|---:|---:|---:|
| Regressão Logística — Baseline | 0.8833 | 0.7162 | 0.7910 | 0.9737 | 0.7733 |
| Regressão Logística — Undersampling | 0.0641 | 0.8851 | 0.1195 | 0.9736 | 0.7515 |
| Random Forest | 0.9573 | 0.7568 | 0.8453 | 0.9525 | 0.8227 |
| XGBoost — scale_pos_weight | 0.5922 | 0.8243 | 0.6893 | 0.9758 | 0.8033 |

Os resultados demonstram diferentes comportamentos entre os modelos.

A Regressão Logística com Undersampling apresentou Recall elevado, porém Precision muito baixa, indicando uma quantidade significativa de falsos positivos.

O XGBoost apresentou o maior Recall entre os modelos mais robustos, porém com redução na Precision.

O Random Forest apresentou o melhor equilíbrio geral entre Precision, Recall, F1-score e Average Precision, sendo selecionado como modelo principal para a etapa de otimização do threshold.

## 🎯 Ajuste do Threshold

Por padrão, modelos de classificação binária utilizam um threshold de `0.5` para converter probabilidades em classes.

Foram avaliados diferentes thresholds no Random Forest:

| Threshold | Precision | Recall | F1-score |
|---|---:|---:|---:|
| 0.1 | 0.6778 | 0.8243 | 0.7439 |
| 0.2 | 0.8026 | 0.8243 | 0.8133 |
| 0.3 | 0.8696 | 0.8108 | 0.8392 |
| **0.4** | **0.9297** | **0.8041** | **0.8623** |
| 0.5 | 0.9580 | 0.7703 | 0.8539 |

O threshold de `0.4` apresentou o maior F1-score entre os valores avaliados.

Em comparação ao threshold padrão de `0.5`, o ajuste aumentou o Recall, permitindo identificar uma proporção maior de fraudes, enquanto manteve uma Precision elevada.

Por esse motivo, o **Random Forest com threshold de 0.4** foi selecionado como configuração final do experimento.

## 🏆 Resultado Final

O modelo selecionado foi:

**Random Forest Classifier com threshold de decisão de 0.4**

Resultados obtidos:

- **Precision:** 0.9297
- **Recall:** 0.8041
- **F1-score:** 0.8623

A configuração apresentou um equilíbrio adequado entre a capacidade de detectar transações fraudulentas e a redução de falsos alertas no cenário analisado.

## 🛠️ Tecnologias Utilizadas

- Python
- Pandas
- Scikit-learn
- Imbalanced-learn
- XGBoost
- Matplotlib
- Google Colab
- Git
- GitHub

## 📂 Estrutura do Projeto

```text
fraud-transaction-detection/
│
├── notebooks/
│   └── fraud_detection.ipynb
│
├── .gitignore
├── LICENSE
└── README.md
```

## ▶️ Como Executar

O projeto foi desenvolvido utilizando o Google Colab.

Para executar o notebook:

1. Faça o clone ou download deste repositório;
2. Abra o arquivo `fraud_detection.ipynb` no Google Colab ou em um ambiente compatível com Jupyter Notebook;
3. Execute as células sequencialmente;
4. O dataset será carregado automaticamente por meio da URL definida no notebook.

Caso seja necessário instalar as dependências, utilize:

```bash
pip install pandas scikit-learn imbalanced-learn xgboost matplotlib
```

## 💡 Principais Aprendizados

O desenvolvimento deste projeto permitiu explorar conceitos importantes relacionados a:

- Análise exploratória de dados;
- Pré-processamento de dados;
- Prevenção de data leakage;
- Classificação binária;
- Dados altamente desbalanceados;
- Random Undersampling;
- Regressão Logística;
- Random Forest;
- XGBoost;
- Avaliação de modelos de Machine Learning;
- Precision, Recall e F1-score;
- Curvas ROC e Precision-Recall;
- Ajuste de threshold;
- Aplicação de Machine Learning ao contexto de detecção de fraudes.

## 🚀 Possíveis Melhorias Futuras

Como evolução do projeto, podem ser exploradas:

- Seleção do threshold utilizando conjunto de validação independente;
- Validação cruzada estratificada;
- Otimização de hiperparâmetros;
- Técnicas adicionais para tratamento de dados desbalanceados;
- Métodos não supervisionados de detecção de anomalias;
- Explicabilidade de modelos com SHAP;
- Criação de pipeline completo de pré-processamento e treinamento;
- Persistência e disponibilização do modelo por meio de uma API.

## ⚠️ Limitações

O projeto possui caráter educacional e utiliza um dataset público para experimentação.

O threshold final foi selecionado com base nos resultados observados no conjunto de teste. Em um cenário de produção, recomenda-se utilizar um conjunto de validação independente ou validação cruzada para selecionar hiperparâmetros e thresholds, preservando o conjunto de teste exclusivamente para a avaliação final.

Os resultados do modelo devem ser interpretados como suporte à identificação de padrões potencialmente fraudulentos e não como um mecanismo definitivo de decisão financeira.

## 📄 Licença

Este projeto está sob a licença MIT.

## 👩‍💻 Autora

Desenvolvido por **Nathalia De Bellis Gomes** como projeto de estudo e aplicação prática de Machine Learning para detecção de fraudes em transações financeiras.
