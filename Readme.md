# Pipeline ETL em Python com Enriquecimento de Dados

## 📌 Descrição do Projeto

Este projeto implementa um pipeline ETL (Extract, Transform, Load) em Python,
utilizando dados simulados de clientes de um banco fictício.

O objetivo é demonstrar, de forma prática, o fluxo completo de tratamento de dados,
aplicação de regras de negócio e geração de informações enriquecidas, simulando
um cenário real do mercado financeiro.

---

## 🛠️ Tecnologias Utilizadas

- Python 3
- Pandas
- Google Colab (ambiente de execução)
- CSV como fonte e destino de dados

---

## 🔄 Estrutura do Pipeline ETL

### 1️⃣ Extract (Extração)

- Leitura de um arquivo CSV contendo dados de clientes bancários.
- Utilização da biblioteca Pandas para ingestão dos dados.

### 2️⃣ Transform (Transformação)

Nesta etapa são aplicadas diversas operações, incluindo:

- Padronização dos nomes das colunas
- Conversão de tipos de dados (numéricos e datas)
- Criação de regras de negócio:
  - Classificação do cliente (Básico, Padrão ou Premium)
  - Identificação de inadimplência
- Filtragem apenas de clientes ativos
- Geração de mensagens personalizadas de marketing

#### Enriquecimento com IA (Simulado)

A geração das mensagens de marketing foi implementada por meio de uma função mock,
simulando o comportamento de uma API de Inteligência Artificial.

Essa abordagem foi adotada porque o acesso à API da OpenAI requer um plano pago.
A estrutura do código foi preparada para futura integração com a API real,
bastando substituir a função mock pela chamada oficial.

---

### 3️⃣ Load (Carga)

- Exportação do conjunto de dados final para um novo arquivo CSV,
contendo apenas clientes ativos e já enriquecidos.

---

## 📂 Arquivos Gerados

- `clientes_banco_final.csv`  
Arquivo final com dados tratados, regras de negócio aplicadas e mensagens geradas.

---

## 🚀 Possíveis Evoluções

- Integração com a API da OpenAI para geração real de mensagens
- Persistência em banco de dados relacional
- Criação de dashboards para visualização dos dados
- Automatização do pipeline

---

## 👨‍💻 Autor

Projeto desenvolvido para fins educacionais, com foco no aprendizado de ETL,
engenharia de dados e boas práticas em Python.
