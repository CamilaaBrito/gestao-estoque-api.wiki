# Relatório de Sessão de Teste Exploratório
*Inspirado no artigo de John Bach sobre Session-Based Test Management (2001)*

**Data e Hora:** 29 de abril de 2026  
**Testador:** Camila Brito  
**Módulo:** Cadastro de Itens (`POST /items`)

---

### 1. Test Charter
**Explore:** O endpoint de cadastro de itens da API  
**Com:** As heurísticas de teste de strings de Elisabeth Hendrickson (caracteres especiais, limites de contorno, espaços e injeção)  
**Para descobrir:** Falhas de validação de entrada, falta de sanitização, inconsistências de esquema e possíveis vulnerabilidades de segurança (SQLi, XSS, DoS).

**Tamanho da Sessão:** 30 minutos

---

### 2. Notas da Sessão
*   **(I) Configuração:** Utilizado Postman para disparar requisições JSON. O banco de dados atual opera em memória com objeto Json puro em memória RAM.
*   **(I) Validação:** Testada a inserção de strings com 1.000+ caracteres e caracteres especiais de controle HTML (ex: `<script>`). A API não barrou nenhuma entrada.
*   **(R) Risco de Disponibilidade (DoS):** A ausência de limites no tamanho das strings pode permitir ataques de exaustão de memória (Heap Space), especialmente sensível em bancos em memória.

---

### 3. Defeitos Identificados
1.  **Ausência de limite (Max Length):** O sistema aceita nomes com extensões arbitrárias (testado até 1.000 caracteres) sem truncar ou validar.
2.  **Falta de Sanitização:** Permite a inserção de tags `<script>` e outros elementos HTML no campo `name`.


---

### 4. Perguntas para o Time de Desenvolvimento
1.  **Regra de Negócio:** Existe uma especificação técnica de tamanho máximo para o campo `name` e `unit` para evitar quebras no layout do Front-end?
2.  **Segurança:** Os dados cadastrados via API passarão por algum processo de sanitização antes de serem exibidos em dashboards ou relatórios?



---
