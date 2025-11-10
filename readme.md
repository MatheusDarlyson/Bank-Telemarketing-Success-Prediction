# 🏦 Bank Telemarketing Success Prediction (ML Classification)

Este projeto é uma atividade avançada de Machine Learning (ML) focada em **classificação**, utilizando um dataset real do setor bancário. O objetivo é construir e avaliar modelos de ML capazes de **prever se um cliente assinará um depósito a prazo** (a variável alvo) após ser contatado por uma campanha de telemarketing.

O notebook (`Atividade III - Machine Learning Classificação continuação.ipynb`) provavelmente explora a aplicação de diferentes algoritmos de ML, otimização de hiperparâmetros e análise de resultados.

## 📁 Arquivos e Dataset

O projeto utiliza o famoso dataset **"Bank Marketing"**, frequentemente empregado para tarefas de classificação.

| Arquivo | Tipo | Descrição |
| :--- | :--- | :--- |
| `bank.csv` | CSV | Versão reduzida do dataset. |
| `bank-full.csv` | CSV | Versão completa do dataset, contendo dados de campanhas de telemarketing diretas de uma instituição bancária portuguesa. |
| `bank-names.txt` | Texto | Arquivo que fornece a **descrição detalhada das colunas** (atributos) do dataset. |
| `Atividade III - Machine Learning Classificação continuação.ipynb` | Jupyter Notebook | Contém o código para pré-processamento de dados, treinamento de modelos de classificação e avaliação de desempenho. |

## 🎯 Objetivo da Classificação

O principal objetivo do modelo é prever a variável `y` (o "Outcome"), que indica se o cliente **assinou (`yes`) ou não (`no`)** o depósito a prazo.

### **Variáveis (Features) Chave:**

O dataset inclui uma rica variedade de variáveis que descrevem o cliente e o contato da campanha:

* **Informações do Cliente:** Idade, tipo de trabalho (`job`), estado civil (`marital`), educação (`education`), status de crédito (`default`, `housing`, `loan`).
* **Informações da Campanha:** Número de contatos (`campaign`), dias desde o último contato (`pdays`), resultado da campanha anterior (`poutcome`).
* **Variáveis Socioeconômicas e Ambientais:** Taxa de emprego (`emp.var.rate`), índice de confiança do consumidor (`cons.conf.idx`), entre outras.

## 💻 Atividades no Notebook

O notebook provavelmente aborda tópicos essenciais para lidar com dados reais e complexos:

1.  **Codificação de Variáveis Categóricas:** Transformar colunas como `job`, `marital` e `education` (que são strings) em formatos numéricos que os modelos de ML possam processar.
2.  **Modelagem e Treinamento:** Aplicação e comparação de modelos de classificação (e.g., Regressão Logística, Random Forest, Gradient Boosting).
3.  **Avaliação:** Uso de métricas apropriadas para classificação, como Acurácia, **Precisão, Recall e F1-Score**, além da Matriz de Confusão.