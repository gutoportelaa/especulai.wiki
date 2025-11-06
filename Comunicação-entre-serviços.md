# Comunicação entre Serviços

## Fluxo de Comunicação

1. **Usuário → Front-end (React)**
   - Faz pesquisa (cidade, bairro, tipo).
   - Envia requisição HTTP/HTTPS para a API.

2. **Front-end → API (Laravel)**
   - API verifica se existe resultado no Redis.
   - Se existir, retorna imediatamente.
   - Se não existir, consulta o serviço de ML.

3. **API → ML Service (Python)**
   - Envia dados da busca.
   - Recebe previsão de preço.

4. **API → Redis**
   - Salva a resposta para futuras consultas.

5. **API → Front-end**
   - Retorna dados formatados ao usuário.

6. **Scraper Worker**
   - Executa periodicamente.
   - Coleta novos dados da OLX.
   - Atualiza banco de dados e dispara re-treino do modelo.

---

## Protocolos e Padrões
- Comunicação via **HTTP/HTTPS**.  
- Estrutura de resposta **JSON padronizada**.  
- Cache implementado com **Redis TTL**.  
- Sincronização assíncrona entre Scraper e ML via fila ou job.  
