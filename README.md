# 📊 Análise de Churn – TelecomX

Este projeto tem como objetivo analisar a evasão de clientes (Churn) da empresa TelecomX, identificando padrões e fatores que influenciam o cancelamento dos serviços, a fim de propor estratégias que ajudem a reduzir a perda de clientes.

# 🧠 Objetivo do Projeto

O churn é um dos principais desafios de empresas de telecomunicações, pois impacta diretamente a receita e os custos de aquisição de novos clientes.
Este projeto busca:

- Entender o perfil dos clientes que mais cancelam
- Identificar fatores financeiros e comportamentais associados à evasão
- Gerar insights que apoiem estratégias de retenção

# 🛠️ Tecnologias Utilizadas

Python 3

- Pandas – Manipulação e tratamento de dados
- Matplotlib – Visualização de dados
- Jupyter Notebook – Ambiente de análise

# 📂 Estrutura do Dataset

O dataset foi disponibilizado em formato JSON aninhado, contendo informações de:

- Perfil do cliente
- Serviços contratados
- Dados financeiros
- Tipo de contrato e pagamento
- Indicador de churn
- Principais colunas após normalização:
- Churn (variável alvo)
- tenure
- Charges.Monthly, Charges.Total
- Contas_Diarias (feature criada)
- Contract, PaymentMethod, InternetService, TechSupport, etc.

# 🧹 Limpeza e Tratamento de Dados

As principais etapas de preparação foram:

- Normalização do JSON aninhado em colunas planas
- Conversão de variáveis numéricas para float
- Tratamento de valores ausentes em Charges.Total
- Padronização de variáveis categóricas (Yes/No → 1/0)
- Criação da variável Contas_Diarias (custo médio diário por cliente)