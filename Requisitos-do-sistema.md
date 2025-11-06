# Requisitos do Sistema

## Requisitos Funcionais

| ID | Requisito | Descrição |
|----|------------|-----------|
| RF01 | Pesquisa de imóveis | O sistema deve permitir pesquisar por cidade e bairro. |
| RF02 | Previsão de preço | Deve exibir estimativa baseada no modelo ML. |
| RF03 | Cache de resultados | Consultas devem ser armazenadas no Redis. |
| RF04 | Coleta automatizada | O scraper deve buscar novos dados da OLX. |
| RF05 | Re-treino de modelo | O ML deve atualizar modelo ao detectar novos dados. |
| RF06 | Interface responsiva | Front-end deve adaptar-se a diferentes telas. |
| RF07 | Orquestração central | Laravel deve controlar todas as comunicações. |

---

## Requisitos Não Funcionais

| ID | Requisito | Descrição |
|----|------------|-----------|
| RNF01 | Containerização | Todos os serviços devem rodar em Docker. |
| RNF02 | Escalabilidade | Cada serviço deve ser independente. |
| RNF03 | Desempenho | Tempo médio de resposta < 2s. |
| RNF04 | Log e monitoramento | Registrar erros e requisições. |
| RNF05 | Comunicação REST | Serviços comunicam-se via HTTP/HTTPS. |
| RNF06 | Padrões de código | PSR-12 (PHP) e PEP8 (Python). |

---

## Requisitos de Infraestrutura

- **Docker Compose** com serviços:
  - frontend (React)
  - api (Laravel)
  - ml_service (Python)
  - mysql
  - redis
  - scraper