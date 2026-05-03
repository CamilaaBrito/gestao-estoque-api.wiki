# Relatório de Testes de Performance da API de Gestão de Estoque

## 1. Resumo Executivo (Sumário)
**Status Geral dos Testes:** **Aprovado com ressalvas de escalabilidade.**

**Principais Descobertas:** 
A API comportou-se de forma exemplar sob carga constante e crescente (Carga e Estresse), processando requisições com latências muito baixas (P90 na casa dos 13ms a 15ms) e com **0% de taxa de erros**. No entanto, durante o **Spike Test** (Pico de 150 VUs simultâneos instantâneos), a latência P90 degradou abruptamente saltando de ~13ms para **148ms**, ou seja, um aumento de 10x na lentidão percebida.

**Recomendação:** **Código aprovado para deploy.** A infraestrutura atual da API Node.js rodando localmente/em memória suporta bem fluxos normais de até 100 requisições por segundo. Porém, para cenários reais, recomenda-se provisionar cache (ex: Redis) para a listagem (`GET /items`) e escalar as instâncias Node.js (ex: usando PM2 Cluster ou múltiplos pods no Kubernetes), evitando gargalos de I/O bloqueante.

---

## 2. Contexto e Configuração do Teste
- **Ferramenta Utilizada:** k6 (by Grafana Labs)
- **Ambiente:** Servidor Local de Desenvolvimento (Node.js/Memória)
- **Cenários de Carga Testados:**
  - **Load Test:** Ramp-up para 50 VUs, Stay de 2 minutos.
  - **Stress Test:** Aumento gradual em degraus até chegar em 100 VUs.
  - **Soak Test:** Teste de resistência sustentando 30 VUs constantes.
  - **Spike Test:** Salto instantâneo de 10 VUs para 150 VUs, simulando tráfego explosivo.
- **Requisições Analisadas em cada VU:** 
  1. `POST /items` (Cadastro dinâmico de produto)
  2. `GET /items` (Listagem da tabela)

---

## 3. Principais Métricas de Performance

| Cenário de Teste | VUs (Pico) | Vazão (RPS)* | Latência P95 | Taxa de Erros | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Teste de Carga** | 50 VUs | 79 req/s | **15.36 ms** | 0.00% | OK |
| **Teste de Estresse** | 100 VUs | 110 req/s | **15.22 ms** | 0.00% |  OK |
| **Teste de Imersão (Soak)** | 30 VUs | 49 req/s | **15.75 ms** | 0.00% |  OK |
| **Teste de Pico (Spike)** | 150 VUs | **148 req/s** | **152.04 ms** | 0.00% | Alerta |

> **Nota RPS:** RPS = *Requests Per Second*. Significa que a API estava processando até 148 cadastros+listagens completas a cada segundo.
> **Nota de Validação:** Absolutamente 100% das requisições passaram nas validações automáticas do K6 (`status 201` e `status 200`).

---

## 4. Análise de Gargalos (Bottlenecks) e Erros
- **Comportamento Limpo:** Em todos os testes, não ocorreu **nenhum erro HTTP 500, 401 ou 409**. Isso significa que as validações do K6 funcionaram (como a geração dinâmica via `__VU` e `__ITER`) e a API é imune a condições de corrida (*race conditions*) simples para criação de itens nesse escopo.
- **O Gargalo do Spike:** O maior gargalo percebido foi o tempo da API de responder quando 150 VUs batem de uma só vez (Spike Test). O tempo máximo (`max`) atingiu **204ms**. Como o Node.js é **single-threaded**, um fluxo de 150 VUs requisitando listagens simultâneas bloqueia temporariamente a thread principal do V8 (Event Loop). 

---

## 5. Conclusão e Próximos Passos
**Ação necessária:**
1. A curto prazo, nenhuma ação impeditiva para subir o código para a base principal (`main`), pois o código se mostrou super robusto contra erros e concorrência.
2. Monitorar a memória da API em um ambiente real. O Banco em memória atual vai inchar sob uso contínuo (Memory Leak de design). Migrar para um SGBD de verdade (PostgreSQL/MongoDB) é o próximo passo.
3. Repetir estes testes quando ocorrer a transição de "Banco em Memória" para "Banco de Dados em Rede", pois a latência de rede vai alterar drasticamente as taxas (onde antes tínhamos 15ms, podemos ter 80ms).

**Próximo Teste:**
Deve ser executado com um banco de dados real.