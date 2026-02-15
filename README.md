# azure-functions-car-rental

Arquitetura serverless para aluguel de carros utilizando **Azure Functions** e padrão **BFF (Backend For Frontend)**, com foco em escalabilidade, baixo acoplamento e design cloud-native.

---

## 📌 Visão Geral

Este projeto representa uma solução backend para o domínio de **aluguel de carros**, construída com base em **computação serverless na Microsoft Azure**.  
A aplicação explora conceitos modernos de arquitetura, separando responsabilidades entre API, processamento de negócio e pagamento.

O objetivo principal é demonstrar **capacidade de desenho de arquitetura**, **configuração de ambiente cloud** e **desenvolvimento backend orientado a eventos**, indo além de um simples CRUD.

---

## 🧠 Principais Conceitos Aplicados

- Arquitetura **BFF (Backend For Frontend)**
- **Azure Functions** (Serverless Computing)
- Separação de responsabilidades
- Processamento assíncrono
- Design cloud-native
- Integração entre serviços desacoplados

---

## 📐 Arquitetura da Solução

A arquitetura foi desenhada para ser simples, escalável e de baixo custo operacional.

### Componentes principais:

- **API BFF – Aluguel de Carros**
  - Camada de entrada da aplicação
  - Centraliza regras de orquestração
  - Facilita consumo por aplicações frontend

- **Azure Function – RentProcess**
  - Responsável pelo processamento do aluguel
  - Validação de dados
  - Execução das regras de negócio

- **Azure Function – Payment**
  - Serviço isolado para simulação de pagamento
  - Mantém o domínio financeiro desacoplado

Esse modelo permite escalar cada parte de forma independente e facilita futuras evoluções.

---

## ☁️ Configuração do Ambiente Cloud (Azure)

Durante o projeto foram trabalhados os seguintes pontos:

- Criação e configuração de **Azure Functions**
- Uso de variáveis de ambiente
- Organização de recursos no Azure Portal
- Entendimento do modelo **pay-as-you-go**
- Execução sob demanda, sem servidores dedicados

---

## ⚙️ Desenvolvimento da API BFF – Aluguel de Carros

A API BFF foi responsável por:

- Expor endpoints REST
- Receber solicitações de aluguel
- Orquestrar chamadas entre funções
- Padronizar contratos de request e response

Esse padrão melhora a experiência do frontend e reduz acoplamento direto com serviços internos.

---

## 🔄 Azure Function – RentProcess

A função **RentProcess** implementa:

- Processamento do fluxo de aluguel
- Validação de dados recebidos
- Execução das regras de negócio
- Preparação da solicitação de pagamento

Utilizar Azure Functions trouxe simplicidade operacional e escalabilidade automática.

---

## 💳 Integração com Pagamento

O fluxo de pagamento foi tratado como um serviço independente, permitindo:

- Maior segurança
- Facilidade de manutenção
- Possibilidade de troca futura por gateways reais
- Melhor organização do domínio financeiro

---

## 🛠️ Tecnologias Utilizadas

- **Microsoft Azure**
- **Azure Functions**
- **API REST**
- **Arquitetura BFF**
- **Serverless Architecture**
- **Git & GitHub**

---

## 📸 Evidências do Projeto

> 📷 Recomenda-se adicionar imagens demonstrando:
- Diagrama de arquitetura
- Azure Portal com Functions criadas
- Estrutura do projeto
- Testes de endpoints

Exemplo de organização:
/images
├── architecture.png
├── azure-functions.png
└── api-tests.png

yaml
Copiar código

---

## 🚀 Possíveis Evoluções

- Autenticação com **Azure AD**
- Persistência com **Azure SQL** ou **Cosmos DB**
- Observabilidade com **Application Insights**
- Pipeline CI/CD com **GitHub Actions**
- Integração com gateway de pagamento real

---

## 🎯 Aprendizados Consolidados

Este projeto consolidou conhecimentos em:

- Arquitetura cloud moderna
- Serverless computing
- Design de APIs
- Separação de domínios
- Pensamento arquitetural aplicado a problemas reais

Mais do que um exercício técnico, este projeto simula decisões comuns em ambientes de produção.

---

## 🔗 Projeto de Referência

Projeto base utilizado como apoio conceitual:  
https://github.com/digitalinnovationone/Microsoft_Application_Platform

---

## 👨‍💻 Autor

**Roberto César Yanes**  
GitHub: https://github.com/YANES1957
