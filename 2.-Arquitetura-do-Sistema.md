# Arquitetura do Sistema

## Estrutura em Camadas

O sistema é composto por **três camadas principais**, cada uma dockerizada em um serviço independente:

1. **Front-end (React)** – interface gráfica de interação com o usuário.  
2. **Back-end/API (Laravel/PHP)** – responsável por orquestrar as requisições, gerenciar cache e controlar o scraping.  
3. **Serviço de Machine Learning (Python)** – responsável por treinar e expor modelos de previsão de preços.

### Serviços Auxiliares
- **MySQL** – banco de dados relacional.  
- **Redis** – sistema de cache.  
- **Scraping Worker** – processo assíncrono para coleta automatizada de dados da OLX.

---

## Componentes e Comunicação
<img width="1123" height="741" alt="image" src="https://github.com/user-attachments/assets/f42eefd6-218a-4e4b-8984-99ddb9605a36" />

