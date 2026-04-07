# 🚀 Desafio SAP BTP – Integração com SAP Integration Suite

## 📌 Visão Geral

Este projeto foi desenvolvido com o objetivo de simular um cenário real de integração utilizando o **SAP BTP (Business Technology Platform)** e o **SAP Integration Suite**.

A proposta é demonstrar, na prática, como um middleware pode atuar na comunicação entre sistemas, recebendo dados, processando informações e consumindo serviços externos de forma dinâmica.

---

## 🎯 Objetivo

O fluxo de integração foi pensado para resolver um problema simples, porém muito comum no mundo real:

- Receber um CNPJ via requisição HTTP  
- Processar e extrair esse dado do payload  
- Consumir uma API externa (ReceitaWS)  
- Retornar os dados da empresa de forma estruturada  

---

## 🧱 Arquitetura da Solução
Client → HTTP → Integration Suite (iFlow) → ReceitaWS API → Response

-----

### 🔍 Como isso funciona na prática

- **Client** → Pode ser um Postman, sistema web ou aplicação externa  
- **Integration Suite** → Atua como middleware, orquestrando toda a lógica  
- **ReceitaWS API** → Fonte externa de dados (consulta de CNPJ)  
- **Response** → Retorno final com os dados da empresa  

---

## 🛠️ Tecnologias Utilizadas

- SAP BTP (Business Technology Platform)  
- SAP Integration Suite  
- Cloud Foundry Environment  
- REST API  
- JSON  

---

## 🔄 Estrutura do iFlow

O iFlow foi estruturado de forma simples e eficiente:

### 1. HTTP Sender  
Responsável por receber a requisição (POST) com o payload JSON  

### 2. Content Modifier  
Realiza a extração do campo `cnpj` do body da requisição  

### 3. Property  
Armazena o valor do CNPJ de forma dinâmica para reutilização no fluxo  

### 4. Request Reply  
Executa a chamada HTTP GET para a API externa  

### 5. Response  
Retorna o resultado da integração para o cliente  

🌐 Endpoint Externo
https://www.receitaws.com.br/v1/cnpj/${property.cnpj}

💡 Boas Práticas Aplicadas

✔ Uso de propriedades dinâmicas para desacoplamento
✔ Separação clara entre entrada e saída
✔ Estrutura simples e reutilizável
✔ Preparação para cenários escaláveis
✔ Aplicação de conceitos de middleware

🚨 Desafio Técnico Encontrado

Durante a execução do projeto, enfrentei um problema real no ambiente trial do SAP BTP:

Falha no bootstrap do Integration Suite
Roles não foram criadas automaticamente
Erro de acesso ao ambiente (/unauthorized)
🧠 Análise Técnica

O problema está diretamente ligado à ausência de roles essenciais como:

IntegrationSuite_Administrator
IntegrationSuite_Developer

Sem essas permissões, não é possível acessar o ambiente nem ativar as capabilities necessárias.

🛠️ Solução Proposta

Em um cenário real (ambiente produtivo), a solução seria:

Reprovisionar o tenant corretamente
Garantir a criação das roles automaticamente
Ajustar entitlements e permissões
Utilizar ambiente licenciado SAP
🚀 Possíveis Evoluções

O projeto pode evoluir facilmente para cenários mais robustos, como:

🔐 Autenticação via OAuth2
📊 Monitoramento de integrações
🔗 Integração com SAP S/4HANA
🌐 Gerenciamento de APIs (API Management)
⚠️ Tratamento avançado de erros
📊 Conclusão

Mesmo com limitações do ambiente trial, foi possível:

Estruturar completamente um fluxo de integração
Aplicar boas práticas do SAP Integration Suite
Demonstrar entendimento de arquitetura de integração
Diagnosticar um problema real de provisionamento

Este projeto reforça não apenas a parte técnica, mas também a capacidade de análise e resolução de problemas — algo essencial no dia a dia de um profissional SAP.

👨‍💻 Autor
Wellington Ferreira da Silva
Analista de Integração | SAP BTP | Cloud Integration

---

## 📥 Payload de Entrada

```json
{
  "cnpj": "03644489000190"
}

