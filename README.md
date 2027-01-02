<img width="751" height="500" alt="synthetic-identity-fraud-detection-ai" src="https://github.com/user-attachments/assets/668ede7d-59f1-408d-8867-f7f8b7d1c496" />


# 💳 Detecção de Fraudes em Cartões de Crédito com PySpark ML

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)

Repositório criado para armazenar projetos práticos desenvolvidos na disciplina de **Big Data I** da **UNICAMP** (Prof. Ulisses Martins Dias)[cite: 1]. 

Este projeto apresenta um **Pipeline de Aprendizado Supervisionado utilizando PySpark MLlib** para detectar transações fraudulentas em um cenário de dados altamente desbalanceados[cite: 1]. Atualmente, o repositório contém o **modelo Baseline** (sem *tuning* de hiperparâmetros), que servirá como ponto de partida para futuras iterações e comparações com outros algoritmos[cite: 1].

---

## 📊 Sobre o Dataset

Os dados utilizados vêm do clássico conjunto **Credit Card Fraud Detection**, disponível no Kaggle. 

> **⚠️ Importante:** Devido ao tamanho do arquivo, o `creditcard.csv` **não** foi enviado para este repositório. Para executar o notebook, faça o download diretamente pelo link abaixo e coloque o arquivo na raiz do projeto:
> * 🔗 **[Download no Kaggle - Credit Card Fraud Detection](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)**

### Dicionário de Dados
O dataset contém **284.807 transações** divididas em 31 colunas:
* `Time`: Tempo decorrido em segundos entre a transação e a primeira transação do dataset.
* `V1` a `V28`: Variáveis numéricas resultantes de uma transformação PCA (dados sensíveis anonimizados).
* `Amount`: Valor financeiro da transação.
* `Class` *(Target)*: `0` = Transação legítima | `1` = Transação fraudulenta.

---

## ⚙️ Arquitetura do Pipeline (PySpark)

O fluxo de Machine Learning foi construído utilizando a API de `Pipeline` do Spark ML para garantir reprodutibilidade e organização:

1. **Ingestão e Inspeção:** Leitura do CSV com `inferSchema=True` e verificação das 284.807 linhas.
2. **Pré-processamento (`VectorAssembler`):** Agrupamento das 30 variáveis numéricas (`Amount`, `Time`, `V1`–`V28`) em uma única coluna vetorial chamada `features`.
3. **Divisão dos Dados:** Split aleatório de **80% para treino** (227.834 linhas) e **20% para validação** (56.973 linhas), com `seed=42`.
4. **Modelagem (Baseline):** `RandomForestClassifier` configurado com `numTrees=50`.

---

## 📈 Resultados do Modelo Baseline

Por se tratar de um dataset onde a grande maioria das transações é legítima, **olhar apenas para a Acurácia (99,94%) é uma armadilha**[cite: 1]. Um modelo que previsse apenas transações normais teria uma acurácia altíssima, mas falharia em seu objetivo principal.

Por isso, a avaliação foi direcionada para a **classe minoritária (`Class = 1`, Fraude)**:

| Métrica | Valor | Foco |
| :--- | :---: | :--- |
| **Accuracy (Global)** | `99.94%` (`0.999403`) | Apenas referência geral (enganosa em dados desbalanceados) |
| **F1 Ponderado (Global)** | `99.94%` (`0.999380`) | Média ponderada considerando o desbalanceamento |
| **PR-AUC** | **`0.7661`** | Principal métrica para dados desbalanceados |
| **Precision (Fraude)** | **`0.8810`** | Dos alertas de fraude emitidos, 88,1% eram realmente fraudes |
| **Recall (Fraude)** | **`0.7551`** | O modelo conseguiu capturar 75,5% de todas as fraudes reais |
| **F1-Score (Fraude)** | **`0.8132`** | Equilíbrio harmônico entre Precision e Recall na classe alvo |

### Matriz de Confusão (Validação)

| Real \ Previsto | `0` (Legítima) | `1` (Fraude) |
| :--- | :---: | :---: |
| **`0` (Legítima)** | **56.865** (Verdadeiro Negativo) | 10 (Falso Positivo) |
| **`1` (Fraude)** | 24 (Falso Negativo) | **74** (Verdadeiro Positivo) |

*(Fonte: execução do notebook com 56.973 transações no conjunto de validação)*

### 💡 Análise do Baseline
Mesmo sem ajuste de hiperparâmetros, o `RandomForestClassifier` alcançou um ponto de partida muito consistente: **identificou 74 fraudes reais gerando apenas 10 falsos alarmes**. Ainda assim, 24 fraudes passaram despercebidas, o que reforça o espaço para melhorias nas próximas etapas.

---

## 🗺️ Próximos Passos (Roadmap)

- [x] Construção do Pipeline Baseline com `RandomForestClassifier`
- [ ] Implementar e comparar com **Regressão Logística** (`LogisticRegression`)
- [ ] Testar técnicas de balanceamento / ajuste de *threshold* de probabilidade
- [ ] Realizar ajuste de hiperparâmetros (*Hyperparameter Tuning* com CrossValidator)
- [ ] Expandir a análise com foco em impacto financeiro e redução de falsos negativos

---

## 🚀 Como Executar

1. Faça o clone deste repositório:
   ```bash
   git clone [https://github.com/Igorpinheiro7/SparkML.git](https://github.com/Igorpinheiro7/SparkML.git)

---

## 👨‍💻 Autor

Igor Costa Pinheiro

Pós-graduando em Data Science — UNICAMP | Analista de Dados
