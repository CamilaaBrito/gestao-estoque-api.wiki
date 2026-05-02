## 1. Épico e Estimativa Geral de Esforço

| Código  | Descrição                                 | Esforço |
| ------- | ----------------------------------------- | ------- |
| EPIC-01 | Gestão de estoque (autenticação + itens + movimentações) | médio   |

---

## 2. User Stories e Estimativa de Esforço

| Código | Descrição                                      | Esforço |
|--------|-----------------------------------------------|--------|
| US-00  | Autenticação de usuário (login)               | fácil |
| US-01  | Criar item com controle de estoque            | fácil |
| US-02  | Registrar entrada de estoque (INPUT)          | médio |
| US-03  | Registrar saída de estoque (USAGE)            | médio |
| US-04  | Consultar histórico de movimentações          | fácil |

---

## 3. Condições de Teste e Camadas

### US-00: Autenticação de Usuário

| ID    | Condição                                           | Resultado Esperado                          | Camada |
|-------|--------------------------------------------------|---------------------------------------------|--------|
| CT-00 | Login com username e password válidos            | Retorna token JWT válido                    | API    |
| CT-01 | Login sem username                               | Erro INVALID_CREDENTIALS                    | API    |
| CT-02 | Login sem password                               | Erro INVALID_CREDENTIALS                    | API    |
| CT-03 | Login com username inválido                      | Erro INVALID_CREDENTIALS (401)              | API    |
| CT-04 | Login com password inválido                      | Erro INVALID_CREDENTIALS (401)              | API    |
| CT-05 | Login com campos vazios                          | Erro INVALID_CREDENTIALS                    | API    |
| CT-06 | Token retornado possui formato JWT válido        | Token estruturado corretamente              | API    |
| CT-07 | Token possui expiração de 8 horas                | Exp claim válida (~8h)                      | API    |
| CT-08 | Acesso com token válido                          | Requisição autorizada                       | API    |
| CT-09 | Acesso com token expirado                        | Erro UNAUTHORIZED (401)                     | API    |
| CT-10 | Acesso sem token                                 | Erro UNAUTHORIZED (401)                     | API    |
| CT-11 | Acesso com token inválido/modificado             | Erro UNAUTHORIZED (401)                     | API    |

---

### US-01: Criar item

| ID    | Condição                                      | Resultado Esperado              | Camada |
|-------|----------------------------------------------|-------------------------------|--------|
| CT-12 | Criar item com todos os campos válidos        | Item criado com sucesso        | API    |
| CT-13 | Criar item com `unit_price = 0`               | Item criado com sucesso        | API    |
| CT-14 | Criar item sem `unit_price`                   | Erro UNIT_PRICE_REQUIRED       | API    |
| CT-15 | Criar item com data inválida                  | Erro INVALID_DATE              | API    |

---

### US-02: Registrar INPUT

| ID    | Condição                                      | Resultado Esperado              | Camada |
|-------|----------------------------------------------|-------------------------------|--------|
| CT-16 | Criar INPUT com dados válidos                | Movimentação criada            | API    |
| CT-17 | INPUT sem `unit_price`                       | Erro UNIT_PRICE_REQUIRED       | API    |
| CT-18 | INPUT com data no passado                    | Erro EXPIRY_DATE_IN_THE_PAST   | API    |
| CT-19 | INPUT atualiza saldo corretamente            | balance_after incrementado     | API    |
| CT-20 | INPUT exige campo unit_price obrigatório     | Erro UNIT_PRICE_REQUIRED       | API    |

---

### US-03: Registrar USAGE

| ID    | Condição                                      | Resultado Esperado              | Camada |
|-------|----------------------------------------------|-------------------------------|--------|
| CT-21 | Criar USAGE válido                           | Movimentação criada            | API    |
| CT-22 | USAGE com `unit_price` enviado               | Erro UNIT_PRICE_NOT_ALLOWED    | API    |
| CT-23 | USAGE maior que saldo                        | Erro INSUFFICIENT_BALANCE      | API    |
| CT-24 | USAGE reduz saldo corretamente               | balance_after decrementado     | API    |

---

### US-04: Histórico de movimentações

| ID    | Condição                                      | Resultado Esperado              | Camada |
|-------|----------------------------------------------|-------------------------------|--------|
| CT-25 | Consultar histórico existente                | Lista retornada                | API    |
| CT-26 | Consultar item inexistente                  | Erro ITEM_NOT_FOUND            | API    |
| CT-27 | Ordenação por data                          | Ordenação correta              | API    |

---

## 4. Missões de Teste Exploratório

### Missão 1: Explorar regras de preço
Investigar como a API valida e processa o campo `unit_price`.

### Missão 2: Explorar consistência de saldo
Validar consistência após múltiplas operações.

### Missão 3: Explorar validação de datas
Investigar comportamento com datas inválidas.

### Missão 4: Explorar autenticação e segurança
Testar tokens inválidos, expirados e acessos não autorizados.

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
| AT-01 | Criar item válido                           | 201 Created            | API    |
| AT-02 | Criar INPUT válido                          | 201 Created            | API    |
| AT-03 | Criar USAGE válido                          | 201 Created            | API    |
| AT-04 | USAGE com saldo insuficiente                | 400 Bad Request        | API    |

---

## 7. Mapeamento dos Dados de Teste

| Dado                | Tipo     | Responsável | Status    |
|---------------------|----------|------------|-----------|
| Item válido         | Positivo | QA         | Concluído |
| Item sem preço      | Negativo | QA         | Concluído |
| Item com validade   | Positivo | QA         | Concluído |
| Credenciais válidas | Positivo | QA         | Concluído |
| Token expirado      | Negativo | QA         | Pendente  |

---

## 8. Defeitos Conhecidos

| ID      | Defeito | Camada |
|---------|--------|--------|
| BUG-01  | Ao informar valor negativo para `unit_price` (ex: -5.5), a API retorna erro 400, porém o code/message indicam erro de formato decimal. Retorno atual: INVALID_DECIMAL / "unit_price deve ser um decimal válido com ate 2 casas". Esperado: INVALID_UNIT_PRICE / "unit_price não pode ser negativo". | API |
| BUG-02  | Sistema permite criar item com prazo de validade zero, podendo comprometer alertas de vencimento. | API |
| BUG-03  | Ao informar valor negativo para `min_estoque`, retorna INVALID_DECIMAL / "min_estoque deve ser um decimal válido com ate 3 casas". Esperado: INVALID_MIN_STOCK / "min_estoque deve ser maior ou igual a 0". | API |

---