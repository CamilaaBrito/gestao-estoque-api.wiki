# Plano de Testes - Sprint 1

## 1. Épico e Estimativa Geral de Esforço

  ------------------------------------------------------------------------
  Código    Descrição                                            Esforço
  --------- ---------------------------------------------------- ---------
  EPIC-01   Gestão de estoque (Autenticação + itens +            médio
            movimentações)                                       

  ------------------------------------------------------------------------

------------------------------------------------------------------------

## 2. User Stories e Estimativa de Esforço

  Código   Descrição                              Esforço
  -------- -------------------------------------- ---------
  US-01    Autenticação de usuário (login)        fácil
  US-02    Cadastrar Novo Item de Estoque         fácil
  US-03    Listar Itens de Estoque                fácil
  US-04    Registrar entrada de estoque (INPUT)   médio
  US-05    Registrar saída de estoque (USAGE)     médio
  US-06    Consultar histórico de movimentações   fácil
  US-07    Visualizar alertas de estoque          médio

------------------------------------------------------------------------

## 3. Condições de Teste e Camadas

### US-01: Autenticação de Usuário

  -------------------------------------------------------------------------------
  ID      Condição                         Resultado Esperado            Camada
  ------- -------------------------------- ----------------------------- --------
  CT-00   Login com username e password    Retorna token JWT válido      API
          válidos                                                        

  CT-01   Login sem username               Erro INVALID_CREDENTIALS      API

  CT-02   Login sem password               Erro INVALID_CREDENTIALS      API

  CT-03   Login com credenciais inválidas  Erro INVALID_CREDENTIALS      API
                                           (401)                         

  CT-04   Token retornado possui formato   Token estruturado             API
          JWT válido                       corretamente                  

  CT-05   Token possui expiração de 8      Exp claim válida (\~8h)       API
          horas                                                          

  CT-06   Acesso com token inválido ou     Erro UNAUTHORIZED (401)       API
          expirado                                                       
  -------------------------------------------------------------------------------

------------------------------------------------------------------------

### US-02: Criar item

  ----------------------------------------------------------------------------
  ID      Condição                            Resultado Esperado      Camada
  ------- ----------------------------------- ----------------------- --------
  CT-07   Criar item com todos os campos      Item criado com sucesso API
          válidos                                                     

  CT-08   Criar item com `unit_price = 0`     Item criado com sucesso API

  CT-09   Criar item sem `unit_price`         Erro                    API
                                              UNIT_PRICE_REQUIRED     

  CT-10   Criar item com data inválida        Erro INVALID_DATE       API
  ----------------------------------------------------------------------------

------------------------------------------------------------------------

### US-03: Listar Itens de Estoque

  ---------------------------------------------------------------------------------
  ID      Condição                              Resultado Esperado         Camada
  ------- ------------------------------------- -------------------------- --------
  CT-11   Listar itens com paginação padrão     Retorna até 20 itens por   API
          (sem parâmetros)                      página                     

  CT-12   Filtrar itens por nome                Retorna apenas itens que   API
          (case-insensitive)                    correspondem ao filtro     

  CT-13   Validar formatação de quantidade e    Quantidade com 2 casas     API
          preço na listagem                     decimais e preço em moeda  
  ---------------------------------------------------------------------------------

------------------------------------------------------------------------

### US-04: Registrar INPUT

  ------------------------------------------------------------------------------
  ID      Condição                            Resultado Esperado        Camada
  ------- ----------------------------------- ------------------------- --------
  CT-14   Criar INPUT com dados válidos       Movimentação criada       API

  CT-15   INPUT sem `unit_price`              Erro UNIT_PRICE_REQUIRED  API

  CT-16   INPUT com data no passado           Erro                      API
                                              EXPIRY_DATE_IN_THE_PAST   

  CT-17   INPUT atualiza saldo corretamente   balance_after             API
                                              incrementado              

  CT-18   INPUT exige campo unit_price        Erro UNIT_PRICE_REQUIRED  API
          obrigatório                                                   
  ------------------------------------------------------------------------------

------------------------------------------------------------------------

### US-05: Registrar USAGE

  -----------------------------------------------------------------------------
  ID      Condição                            Resultado Esperado       Camada
  ------- ----------------------------------- ------------------------ --------
  CT-19   Criar USAGE válido                  Movimentação criada      API

  CT-20   USAGE com `unit_price` enviado      Erro                     API
                                              UNIT_PRICE_NOT_ALLOWED   

  CT-21   USAGE maior que saldo               Erro                     API
                                              INSUFFICIENT_BALANCE     

  CT-22   USAGE reduz saldo corretamente      balance_after            API
                                              decrementado             
  -----------------------------------------------------------------------------

------------------------------------------------------------------------

### US-06: Histórico de movimentações

  ----------------------------------------------------------------------------
  ID      Condição                            Resultado Esperado      Camada
  ------- ----------------------------------- ----------------------- --------
  CT-23   Consultar histórico existente       Lista retornada         API

  CT-24   Consultar item inexistente          Erro ITEM_NOT_FOUND     API

  CT-25   Ordenação por data                  Ordenação correta       API
  ----------------------------------------------------------------------------

------------------------------------------------------------------------

### US-07: Visualizar Alertas de Estoque

  --------------------------------------------------------------------------------
  ID      Condição                               Resultado Esperado       Camada
  ------- -------------------------------------- ------------------------ --------
  CT-26   Item com `total_quantity` ≤            Retorna alerta           API
          `min_estoque`                          LOW_ESTOQUE              

  CT-27   Item com validade dentro do            Retorna alerta           API
          `expiry_lead_time`                     EXPIRING_SOON            

  CT-28   Item com múltiplas condições (estoque  Retorna ambos alertas    API
          baixo + vencimento próximo)            aplicáveis               

  CT-29   Filtrar alertas por tipo LOW_ESTOQUE   Retorna apenas itens com API
                                                 alerta LOW_ESTOQUE       

  CT-30   Filtrar alertas por tipo EXPIRING_SOON Retorna apenas itens com API
                                                 alerta EXPIRING_SOON     

  CT-31   Filtrar alertas por tipo ALL           Retorna todos os itens   API
                                                 com seus alertas         
  --------------------------------------------------------------------------------

------------------------------------------------------------------------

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
| Token expirado      | Negativo | QA         | Pendente  |

---

## 8. Defeitos Conhecidos

| ID      | Defeito | Camada |
|---------|--------|--------|
| BUG-01  | Ao informar valor negativo para `unit_price` (ex: -5.5), a API retorna erro 400, porém o code/message indicam erro de formato decimal. Retorno atual: INVALID_DECIMAL / "unit_price deve ser um decimal válido com ate 2 casas". Esperado: INVALID_UNIT_PRICE / "unit_price não pode ser negativo". | API |
| BUG-02  | Ao informar valor negativo para `min_estoque`, retorna INVALID_DECIMAL / "min_estoque deve ser um decimal válido com ate 3 casas". Esperado: INVALID_MIN_STOCK / "min_estoque deve ser maior ou igual a 0". | API |
| BUG-03  | O sistema permite o cadastro de itens com o campo name excedendo 256 caracteres, sem validação de tamanho. Pode causar inconsistências de dados e possíveis problemas de exibição ou armazenamento. | API |

---