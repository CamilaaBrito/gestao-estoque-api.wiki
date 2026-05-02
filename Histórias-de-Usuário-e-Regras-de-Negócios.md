<html>
<body>
<!--StartFragment--><!-- obsidian --><p>**Gestão de Estoque API**</p>
<h3 data-heading="**US-001: Autenticação de Usuário**"><strong>US-001: Autenticação de Usuário</strong></h3>
<p>Descrição:<br>
<strong>Como</strong> operador de estoque  <br>
<strong>Quero</strong> fazer login na API  <br>
<strong>Para</strong> acessar as funcionalidades de gestão</p>
<h4 data-heading="Critérios de Aceitação:">Critérios de Aceitação:</h4>
<ul>
<li>Login com username e password obrigatórios</li>
<li>Retorna token JWT válido por 8h</li>
<li>Rejeita credenciais vazias ou inválidas (401)</li>
<li>Token expirado rejeita requisições autenticadas</li>
</ul>
<hr>
<h3 data-heading="**US-002: Cadastrar Novo Item de Estoque**"><strong>US-002: Cadastrar Novo Item de Estoque</strong></h3>
<p>Descrição:<br>
<strong>Como</strong> gerente de estoque  <br>
<strong>Quero</strong> cadastrar um novo item  <br>
<strong>Para</strong> começar a gerenciar seu estoque</p>
<h4 data-heading="Critérios de Aceitação:">Critérios de Aceitação:</h4>
<ul>
<li>Nome obrigatório e único (case-insensitive com normalização)</li>
<li>Unidade obrigatória (UN, KG, L, CX, PCT)</li>
<li>Preço unitário obrigatório (≥ 0)</li>
<li>Quantidade inicial obrigatória (≥ 0)</li>
<li>Estoque mínimo obrigatório (≥ 0)</li>
<li>Lead time de validade obrigatório (dias até alerta)</li>
<li>Rejeita nome duplicado (409)</li>
<li>Deve retornar item com ID</li>
</ul>
<h4 data-heading="Considerações Técnicas">Considerações Técnicas</h4>
<ul>
<li>Endpoint: POST /items</li>
<li>Método: POST</li>
</ul>
<hr>
<h3 data-heading="**US-003: Listar Itens de Estoque**"><strong>US-003: Listar Itens de Estoque</strong></h3>
<p><strong>Como</strong> operador de estoque<br>
<strong>Quero</strong> visualizar todos os itens<br>
<strong>Para</strong> monitorar o inventário</p>
<h4 data-heading="Critérios de Aceitação:">Critérios de Aceitação:</h4>
<ul>
<li>Listagem com paginação (padrão: 20 items/página)</li>
<li>Filtro por nome (case-insensitive)</li>
<li>Filtro por status (ativo/inativo)</li>
<li>Ordenação por nome alfabética</li>
<li>Retorna quantidade formatada em 2 casas decimais</li>
<li>Retorna preço formatado em moeda</li>
</ul>
<hr>
<h3 data-heading="**US-004: Atualizar Item de Estoque**"><strong>US-004: Atualizar Item de Estoque</strong></h3>
<p><strong>Como</strong> gerente de estoque<br>
<strong>Quero</strong> editar informações de um item<br>
<strong>Para</strong> manter dados atualizados</p>
<h4 data-heading="Critérios de Aceitação:">Critérios de Aceitação:</h4>
<ul>
<li>Atualização parcial (não obriga todos os campos)</li>
<li>Validação de cada campo individualmente</li>
<li>Permite desativar item (is_active: false)</li>
<li>Preço não pode ser nulo em UPDATE</li>
<li>Rejeita item não encontrado (404)</li>
<li>timestamp updated_at é atualizado</li>
</ul>
<hr>
<h3 data-heading="**US-005: Registrar Entrada de Estoque (INPUT)**"><strong>US-005: Registrar Entrada de Estoque (INPUT)</strong></h3>
<p><strong>Como</strong> operador de recebimento<br>
<strong>Quero</strong> registrar entrada de produtos<br>
<strong>Para</strong> rastrear quantidade e custo</p>
<h4 data-heading="Critérios de Aceitação:">Critérios de Aceitação:</h4>
<ul>
<li>Item_id obrigatório (deve existir)</li>
<li>Quantidade obrigatória (> 0)</li>
<li>Preço unitário obrigatório (≥ 0, pode ser 0 para doações)</li>
<li>Data de validade obrigatória (DD-MM-YYYY futuro)</li>
<li>Atualiza nearest_expiry do item</li>
<li>Calcula balance_after após entrada</li>
<li>Rejeita data passada (400)</li>
</ul>
<hr>
<h3 data-heading="**US-006: Registrar Saída de Estoque (USAGE)**"><strong>US-006: Registrar Saída de Estoque (USAGE)</strong></h3>
<p><strong>Como</strong> operador de saída<br>
<strong>Quero</strong> registrar uso de produtos<br>
<strong>Para</strong> diminuir estoque</p>
<h4 data-heading="Critérios de Aceitação:">Critérios de Aceitação:</h4>
<ul>
<li>Item_id obrigatório (deve existir)</li>
<li>Quantidade obrigatória (> 0, ≤ quantidade disponível)</li>
<li>Sem preço unitário (400 se enviar)</li>
<li>Calcula balance_after</li>
<li>Rejeita se quantidade > total_quantity</li>
</ul>
<hr>
<h3 data-heading="**US-007: Visualizar Alertas de Estoque**"><strong>US-007: Visualizar Alertas de Estoque</strong></h3>
<p><strong>Como</strong> gerente de estoque<br>
<strong>Quero</strong> ver alertas<br>
<strong>Para</strong> tomar ações preventivas</p>
<h4 data-heading="Critérios de Aceitação:">Critérios de Aceitação:</h4>
<ul>
<li>Alerta LOW_ESTOQUE quando total_quantity ≤ min_estoque</li>
<li>Alerta EXPIRING_SOON quando validade próxima ao lead time</li>
<li>Filtro por tipo: LOW_STOCK, LOW_ESTOQUE, EXPIRING_SOON, ALL</li>
<li>Retorna item + lista de alertas aplicáveis</li>
<li>Ordenação por criticidade implícita</li>
</ul>
<hr>
<h2 data-heading="REGRAS DE NEGÓCIO">REGRAS DE NEGÓCIO</h2>

Regra | Impacto | Validação
-- | -- | --
Unidades permitidas | Evita confusão de medida | UN, KG, L, CX, PCT apenas
Quantidade sempre ≥ 0 | Previne negativo | Rejeita USAGE > total_quantity
Data validade nunca passada | Produto seguro | Rejeita dates < today
Aviso de prazo de validade próximo ≥ 1 dia | Alerta com tempo | Valida antes de registrar
Preço ≥ 0 | Custo válido | Rejeita valores negativos
Nome único | Sem duplicação | Case-insensitive + normalizado
Item não pode ser deletado | Histórico preservado | Apenas desativação
Nearest_expiry auto-atualiza | Sempre correto | Após cada INPUT
Rejeita requisições não autorizadas | Segurança e controle de acesso | Rejeita falta de token e token inválido
INPUT sempre soma ao saldo | Atualização consistente do estoque | Toda entrada incrementa o total_quantity


<hr>
<p><strong>Data de Criação:</strong> 30 de Abril de 2026<br>
<strong>Status:</strong> Ativo<br>
<strong>Versão:</strong> 1.0.0</p><!--EndFragment-->
</body>
</html>
