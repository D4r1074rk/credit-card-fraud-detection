# 💳 Detecção de Fraudes em Cartões de Crédito

## 📌 Sobre o projeto

Este projeto tem como objetivo desenvolver e comparar modelos de Machine Learning capazes de identificar possíveis fraudes em transações realizadas com cartões de crédito.

O principal desafio é o desbalanceamento dos dados, pois a quantidade de transações legítimas é muito maior do que a de transações fraudulentas. Por isso, foram utilizadas técnicas para lidar com esse desequilíbrio e métricas adequadas para avaliar a identificação de fraudes.

## 🎯 Objetivos

- Analisar e preparar os dados para o treinamento dos modelos.
- Trabalhar com o desbalanceamento entre transações legítimas e fraudulentas.
- Treinar e comparar diferentes algoritmos de Machine Learning.
- Avaliar os resultados utilizando métricas de classificação.
- Ajustar o threshold de classificação.
- Otimizar os hiperparâmetros com GridSearchCV.
- Interpretar os resultados utilizando Feature Importance e SHAP.

## 📊 Base de dados

Foi utilizado o conjunto de dados de transações com cartões de crédito, disponibilizado por meio do seguinte endereço:

[Credit Card Fraud Detection Dataset](https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv)

O conjunto possui 284.807 registros e 31 colunas, incluindo a variável `Class`, responsável por indicar se uma transação é legítima ou fraudulenta.

- `Class = 0`: transação legítima.
- `Class = 1`: transação fraudulenta.

A base apresenta um grande desbalanceamento entre as classes, tornando a identificação de fraudes um desafio para os modelos.

## 🛠️ Tecnologias e bibliotecas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- SHAP

## ⚙️ Etapas do desenvolvimento

### 1. Análise e preparação dos dados
- Carregamento da base de dados diretamente por uma URL.
- Análise inicial das informações.
- Transformação da variável `Amount` utilizando `log1p`.
- Separação entre variáveis independentes e variável-alvo.
- Divisão dos dados em treinamento e teste, utilizando `train_test_split` com estratificação.
- Padronização dos dados para a Regressão Logística.

### 2. Tratamento do desbalanceamento
Foram utilizadas estratégias diferentes de acordo com cada algoritmo:

- Regressão Logística: `class_weight='balanced'`.
- Random Forest: `class_weight='balanced'`.
- XGBoost: `scale_pos_weight`.

### 3. Treinamento dos modelos

Foram treinados três algoritmos:

- Regressão Logística (Logistic Regression).
- Random Forest.
- XGBoost.

### 4. Avaliação e comparação

Os modelos foram avaliados utilizando:

- Precision.
- Recall.
- F1-score.
- ROC-AUC.
- Average Precision (AP).

Também foram geradas as curvas ROC e Precision-Recall para facilitar a comparação dos resultados.

### 5. Ajuste do threshold

Foi realizado um teste utilizando threshold de 0,3, com o objetivo de avaliar como a alteração do limite de classificação influencia a identificação de fraudes.

### 6. Otimização com GridSearchCV

Foi utilizado GridSearchCV para testar diferentes combinações de hiperparâmetros do Random Forest, utilizando Average Precision como métrica de avaliação e validação cruzada com três divisões.

### 7. Interpretabilidade

Foram utilizadas duas abordagens:

- **Feature Importance:** para identificar as variáveis mais importantes para o Random Forest.
- **SHAP:** para analisar a contribuição das variáveis nas previsões do modelo.

## 📈 Resultados

### Comparação dos modelos

Resultados obtidos no conjunto de teste para a classe de fraudes:

| Modelo | Precision | Recall | F1-score |
|---|---:|---:|---:|
| Regressão Logística | 0,06 | 0,92 | 0,11 |
| Random Forest | 0,96 | 0,74 | 0,84 |
| XGBoost | 0,50 | 0,85 | 0,63 |

### ROC-AUC e Average Precision

| Modelo | ROC-AUC | Average Precision |
|---|---:|---:|
| Regressão Logística | 0,9711 | 0,7113 |
| Random Forest | 0,9529 | 0,8543 |
| XGBoost | 0,9734 | 0,8384 |

O XGBoost apresentou o maior ROC-AUC, enquanto o Random Forest obteve o maior Average Precision.

### Resultado do Random Forest com threshold 0,3

Após o ajuste do threshold, o Random Forest apresentou os seguintes resultados para a classe de fraudes:

| Métrica | Resultado |
|---|---:|
| Precision | 0,92 |
| Recall | 0,85 |
| F1-score | 0,88 |

Essa alteração aumentou o Recall em relação ao threshold padrão de 0,5, mantendo uma Precision elevada.

## 🔎 Análise de importância das variáveis

Na análise de Feature Importance do Random Forest, as cinco variáveis com maior importância foram:

1. V14
2. V10
3. V12
4. V4
5. V17

Na análise SHAP, as cinco variáveis mais relevantes foram:

1. V12
2. V14
3. V4
4. V10
5. V3

Os resultados ajudam a compreender quais variáveis tiveram maior influência nas previsões dos modelos.

## 🏁 Conclusão

O desenvolvimento deste projeto permitiu compreender e aplicar diferentes técnicas de Machine Learning em um problema de classificação com dados altamente desbalanceados.

Os resultados demonstraram que cada algoritmo apresentou características diferentes. A Regressão Logística teve um Recall elevado, mas também muitos falsos positivos. O XGBoost apresentou o maior ROC-AUC, enquanto o Random Forest obteve o melhor Average Precision.

Considerando o equilíbrio entre Precision, Recall e F1-score, o Random Forest com threshold de 0,3 apresentou o resultado mais interessante neste experimento, alcançando F1-score de 0,88 para a classe de fraudes.

Além disso, a utilização de GridSearchCV, Feature Importance e SHAP permitiu aprofundar a avaliação e a interpretação dos resultados.

## ▶️ Como executar

O projeto foi desenvolvido utilizando Python e Google Colab.

1. Faça o download do arquivo `.ipynb` deste repositório.
2. Acesse o [Google Colab](https://colab.research.google.com/).
3. Faça o upload do notebook.
4. Execute as células em ordem.

As bibliotecas necessárias podem ser instaladas com:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost shap
pip install -r requirements.txt
```

---

**Projeto de estudo em Machine Learning — Detecção de Fraudes em Cartões de Crédito.**
