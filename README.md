\# Previsão de Churn — Telco Customer



\## Sobre o projeto

Modelo de machine learning para prever quais clientes de uma

operadora de telecomunicações têm maior probabilidade de cancelar

o serviço (churn), usando dados de 7.043 clientes reais.



\## Perguntas respondidas

\- Quais fatores mais influenciam o cancelamento?

\- Qual modelo performa melhor para prever churn?

\- Qual o perfil do cliente com maior risco de churn?



\## Principais insights

\- Taxa de churn real: 26.5% dos clientes

\- Melhor modelo: Regressão Logística com ROC-AUC de 0.84

\- Principais fatores: valor cobrado, tempo como cliente e tipo de contrato

\- Clientes com contrato mês a mês têm 42% de churn

\- Clientes com contrato de 2 anos têm menos de 5% de churn

\- Estratégia recomendada: incentivar migração para contratos anuais



\## Modelos treinados

\- Regressão Logística — ROC-AUC: 0.8404

\- Random Forest — ROC-AUC: 0.8250



\## Stack

Python · Pandas · Scikit-learn · Matplotlib · Seaborn · Jupyter Notebook



\## Como reproduzir

1\. Baixe o dataset: https://www.kaggle.com/datasets/blastchar/telco-customer-churn

2\. Coloque o CSV em /data

3\. Instale as dependências: pip install -r requirements.txt

4\. Execute o notebook: notebooks/04\_churn\_prediction.ipynb

