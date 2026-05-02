## 1. Épico e Estimativa Geral de Esforço

| Código  | Descrição                                 | Esforço |
| ------- | ----------------------------------------- | ------- |
| EPIC-01 | Gestão de estoque (Autenticação + itens + movimentações) | médio   |

---

## 2. User Stories e Estimativa de Esforço

| Código | Descrição                                      | Esforço |
|--------|-----------------------------------------------|--------|
| US-01  | Autenticação de usuário (login)               | fácil |
| US-02  | Cadastrar Novo Item de Estoque                | médio |
| US-03  | Listar Itens de Estoque                      | fácil |
| US-04  | Registrar entrada de estoque (INPUT)          | médio |
| US-05  | Registrar saída de estoque (USAGE)            | médio |
| US-06  | Consultar histórico de movimentações          | fácil |
| US-07  | Visualizar alertas de estoque                 | facil |

---

## 3. Condições de Teste e Camadas

### US-01: Autenticação de Usuário

| ID    | Condição                                           | Resultado Esperado                          | Camada |
|-------|--------------------------------------------------|---------------------------------------------|--------|
| CT-00 | Login com username e password válidos            | Retorna token JWT válido                    | API    |
| CT-01 | Login sem username                               | Erro INVALID_CREDENTIALS                    | API    |
| CT-02 | Login sem password                               | Erro INVALID_CREDENTIALS                    | API    |
| CT-03 | Login com credenciais inválidas                  | Erro INVALID_CREDENTIALS (401)              | API    |
| CT-04 | Token retornado possui formato JWT válido        | Token estruturado corretamente              | API    |
| CT-05 | Token possui expiração de 8 horas                | Exp claim válida (~8h)                      | API    |
| CT-06 | Acesso com token inválido ou expirado            | Erro UNAUTHORIZED (401)                     | API    |

---

### US-02: Criar item

| ID    | Condição                                      | Resultado Esperado              | Camada |
|-------|----------------------------------------------|-------------------------------|--------|
| CT-07 | Criar item com todos os campos válidos        | Item criado com sucesso        | API    |
| CT-08 | Criar item com `unit_price = 0`               | Item criado com sucesso        | API    |
| CT-09 | Criar item sem `unit_price`                   | Erro UNIT_PRICE_REQUIRED       | API    |
| CT-10 | Criar item com data inválida                  | Erro INVALID_DATE              | API    |

---

### US-03: Listar Itens de Estoque

| ID    | Condição                                      | Resultado Esperado              | Camada |
|-------|----------------------------------------------|-------------------------------|--------|
| CT-11 | Listar itens sem filtros                     | Retorna lista paginada (20 itens por página) | API |
| CT-12 | Filtrar itens por nome (case-insensitive)    | Retorna itens correspondentes  | API |
| CT-13 | Filtrar itens por status (ativo/inativo)     | Retorna itens filtrados corretamente | API |

---

### US-04: Registrar entrada de estoque (INPUT)

| ID    | Condição                                      | Resultado Esperado              | Camada |
|-------|----------------------------------------------|-------------------------------|--------|
| CT-14 | Criar INPUT com dados válidos                | Movimentação criada            | API    |
| CT-15 | INPUT sem `unit_price`                       | Erro UNIT_PRICE_REQUIRED       | API    |
| CT-16 | INPUT com data no passado                    | Erro EXPIRY_DATE_IN_THE_PAST   | API    |
| CT-17 | INPUT atualiza saldo corretamente            | balance_after incrementado     | API    |
| CT-18 | INPUT exige campo unit_price obrigatório     | Erro UNIT_PRICE_REQUIRED       | API    |

---

### US-05: Registrar saída de estoque (USAGE)

| ID    | Condição                                      | Resultado Esperado              | Camada |
|-------|----------------------------------------------|-------------------------------|--------|
| CT-19 | Criar USAGE válido                           | Movimentação criada            | API    |
| CT-20 | USAGE com `unit_price` enviado               | Erro UNIT_PRICE_NOT_ALLOWED    | API    |
| CT-21 | USAGE maior que saldo                        | Erro INSUFFICIENT_BALANCE      | API    |
| CT-22 | USAGE reduz saldo corretamente               | balance_after decrementado     | API    |

---

### US-06: Consultar histórico de movimentações

| ID    | Condição                                      | Resultado Esperado              | Camada |
|-------|----------------------------------------------|-------------------------------|--------|
| CT-23 | Consultar histórico existente                | Lista retornada                | API    |
| CT-24 | Consultar item inexistente                  | Erro ITEM_NOT_FOUND            | API    |
| CT-25 | Ordenação por data                          | Ordenação correta              | API    |

---

### US-07: Visualizar Alertas de Estoque

| ID    | Condição                                                                 | Resultado Esperado                          | Camada |
|-------|-------------------------------------------------------------------------|---------------------------------------------|--------|
| CT-26 | Item com `total_quantity` ≤ `min_estoque`                               | Retorna alerta LOW_ESTOQUE                  | API    |
| CT-27 | Item com validade dentro do `expiry_lead_time`                          | Retorna alerta EXPIRING_SOON                | API    |
| CT-28 | Item com múltiplas condições (estoque baixo + vencimento próximo)       | Retorna ambos alertas aplicáveis            | API    |
| CT-29 | Filtrar alertas por tipo LOW_ESTOQUE                                    | Retorna apenas itens com alerta LOW_ESTOQUE | API    |
| CT-30 | Filtrar alertas por tipo EXPIRING_SOON                                  | Retorna apenas itens com alerta EXPIRING_SOON | API |
| CT-31 | Filtrar alertas por tipo ALL                                            | Retorna todos os itens com seus alertas     | API    |

---

---

## 4. Missões de Teste Exploratório

### Missão 1: 
**Explore** o cadastro de item  
**Com** as heurísticas de teste de strings da Elisabeth Hendrickson  
**Para descobrir** como o sistema lida com diferentes tipos de entradas de texto e identificar falhas de validação, inconsistências e possíveis vulnerabilidades.

### Missão 2:
**Explore** a validação de datas de validade na API  
**Com** a abordagem contrária, testando cenários que o sistema não deveria aceitar (datas inválidas, relações incoerentes e valores fora do domínio permitido)  
**Para descobrir** falhas de validação, ausência de regras no backend e respostas incorretas da API.

### Missão 3: 
**Explore** consistência de saldo  
**Com** sequências de entradas, saídas, operações concorrentes e variações de valores (usando heurísticas do Explore It! como combinação de ações, repetição e estados do sistema)  
**Para descobrir** se há inconsistências após múltiplas operações no cálculo do saldo, falhas de atualização e riscos de integridade dos dados.

---

## 5. Testes Não Funcionais

| Tipo        | Teste                                              | Resultado Esperado        |
|------------|----------------------------------------------------|--------------------------|
| Performance | 100 requisições simultâneas em /movements         | < 2 segundos             |
| Segurança   | Payload inválido                                  | API não deve quebrar     |
| Validação   | Tipos incorretos                                  | Erro controlado          |

---

## 6. Automação de Testes

Ferramentas:
- Supertest
- Mocha
- Chai
- Postman
- k6

| ID    | Condição                                      | Resultado Esperado      | Camada |
|-------|----------------------------------------------|------------------------|--------|
| AT-00 | Login válido                                 | 200 OK + token         | API    |
| AT-01 | Criar item válido                            | 201 Created            | API    |
| AT-02 | Criar INPUT válido                           | 201 Created            | API    |
| AT-03 | Criar USAGE válido                           | 201 Created            | API    |
| AT-04 | USAGE com saldo insuficiente                 | 400 Bad Request        | API    |

---

## 7. Mapeamento dos Dados de Teste

| Dado                | Tipo     | Responsável | Status    |
|---------------------|----------|------------|-----------|
| Item válido         | Positivo | QA         | Concluído |
| Item sem preço      | Negativo | QA         | Concluído |
| Item com validade   | Positivo | QA         | Concluído |
| Credenciais válidas | Positivo | QA         | Concluído |
| Token expirado      | Negativo | QA         | Concluído |

---

## 8. Defeitos Conhecidos

| ID      | Defeito | Camada |
|---------|--------|--------|
| BUG-01  | Ao informar valor negativo para `unit_price` (ex: -5.5), a API retorna erro 400, porém o code/message indicam erro de formato decimal. Retorno atual: INVALID_DECIMAL / "unit_price deve ser um decimal válido com ate 2 casas". Esperado: INVALID_UNIT_PRICE / "unit_price não pode ser negativo". | API |
| BUG-02  | Ao informar valor negativo para `min_estoque`, retorna INVALID_DECIMAL / "min_estoque deve ser um decimal válido com ate 3 casas". Esperado: INVALID_MIN_STOCK / "min_estoque deve ser maior ou igual a 0". | API |
| BUG-03  | O sistema permite o cadastro de itens com o campo name excedendo 256 caracteres, sem validação de tamanho. Pode causar inconsistências de dados e possíveis problemas de exibição ou armazenamento. | API |

---