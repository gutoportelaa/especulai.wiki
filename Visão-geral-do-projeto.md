# Visão Geral do Projeto

## Nome
**EspeculaAI – Sistema de Previsão de Preços de Imóveis**

## Objetivo
Desenvolver uma aplicação web que permita estimar o preço de imóveis com base em dados coletados automaticamente da OLX e processados por um modelo de Machine Learning.

## Escopo do Projeto

### Escopo Incluído
- Front-end React para interface do usuário.  
- API em Laravel/PHP para orquestração e controle de cache.  
- Serviço de Machine Learning em Python (FastAPI ou Flask).  
- Banco de Dados MySQL.  
- Sistema de cache Redis.  
- Worker de scraping automatizado (Python).  
- Infraestrutura com Docker Compose.  
- Documentação completa na Wiki.  

### Escopo Excluído
- Aplicativo mobile nativo.  
- Integração com outros portais além da OLX.  
- Modelos de ML avançados (deep learning).  

## Entregas Principais
- Interface web responsiva e funcional. 
- API RESTful integrada com cache e ML.  
- Modelo de ML operacional e re-treinável.
- Pipelines de scraping automatizados e reutilizáveis.
- Deploy completo com containers Docker e monitoramento.