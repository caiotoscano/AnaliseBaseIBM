# IBM HR Attrition Analysis

Este projeto utiliza a famosa base IBM HR Attrition Dataset, amplamente utilizada em estudos de People Analytics, Machine Learning e Análise de Rotatividade de Funcionários.

O objetivo é analisar os fatores que influenciam a saída de funcionários (attrition) e desenvolver um modelo preditivo capaz de estimar a probabilidade de um colaborador deixar a empresa.

Sobre o problema:

- A rotatividade de funcionários (attrition) é um dos maiores desafios enfrentados pelas organizações. Altas taxas de turnover podem gerar:

- aumento de custos de recrutamento

- perda de conhecimento interno

- queda de produtividade

- impacto na cultura organizacional

- Através da análise de dados de RH, é possível identificar padrões que indicam maior risco de saída de funcionários e apoiar decisões estratégicas de retenção.

- Este projeto utiliza dados simulados fornecidos pela IBM para explorar esse problema.

Sobre o dataset

O IBM HR Analytics Employee Attrition Dataset contém informações fictícias de funcionários de uma empresa, incluindo características pessoais, profissionais e de satisfação no trabalho.

- Ele é amplamente utilizado para:

- aprendizado de Machine Learning

- projetos de People Analytics

- estudos de classificação preditiva

- Características do dataset

- 1470 funcionários

- 35 variáveis

- Problema de classificação binária

- Variável alvo:

## Attrition

Yes → funcionário saiu da empresa

No → funcionário permaneceu

Principais variáveis do dataset

O dataset inclui diversos tipos de variáveis relacionadas ao perfil do funcionário:

Informações pessoais:

- Age

- Gender

- MaritalStatus

- Education

- EducationField

- Informações profissionais

- JobRole

- Department

- JobLevel

- JobInvolvement

- BusinessTravel

- YearsAtCompany

- YearsInCurrentRole

- YearsSinceLastPromotion

- Informações financeiras

- MonthlyIncome

- PercentSalaryHike

- StockOptionLevel

- Satisfação e ambiente de trabalho

- JobSatisfaction

- EnvironmentSatisfaction

- RelationshipSatisfaction

- WorkLifeBalance

- Experiência e tempo de carreira

- TotalWorkingYears

- TrainingTimesLastYear

- DistanceFromHome

- Objetivos do projeto

## Este projeto busca:

- Explorar os fatores que influenciam o attrition

- Realizar análise exploratória de dados (EDA)

- Criar features relevantes

- Treinar um modelo de Machine Learning

- Construir uma interface interativa utilizando Streamlit para prever o risco de saída de funcionários

- Modelagem preditiva

Etapas do modelo:

1. Tratamento dos dados

2. Codificação de variáveis categóricas

3. Padronização de variáveis

4. Divisão treino/teste

5. Treinamento do modelo

6. Avaliação de desempenho

O modelo treinado foi posteriormente serializado e utilizado em uma aplicação web.

### Aplicação com Streamlit:

Foi desenvolvida uma aplicação web utilizando Streamlit, permitindo que o usuário:

1. Insira características de um funcionário

2. Simule cenários de carreira

3. Visualize a probabilidade de attrition

### A interface inclui:

- Informações pessoais

- Experiência profissional

- Indicadores de satisfação

- Métricas de desempenho

Com base nesses dados, o modelo retorna uma previsão de risco de saída do funcionário.

## Tecnologias utilizadas

- Python

- Pandas

- Scikit-Learn

- Joblib

- Streamlit

- Jupyter Notebook