# Regras de Integridade — MesaFácil

**Grupo:** 03 — MesaFácil | **Versão:** 1.0

## 1. Integridade de entidade
- Todas as tabelas possuem chave primária.
- `ItemPedido` possui PK composta (`id_pedido`, `codigo_item`), impedindo duplicidade do mesmo item no mesmo pedido nesta proposta.

## 2. Integridade referencial
- `ItemCardapio.id_categoria` referencia `Categoria.id_categoria`.
- `Atendimento.numero_mesa` referencia `Mesa.numero_mesa`.
- `Pedido.id_atendimento` referencia `Atendimento.id_atendimento`.
- `ItemPedido.id_pedido` referencia `Pedido.id_pedido`.
- `ItemPedido.codigo_item` referencia `ItemCardapio.codigo_item`.

## 3. Domínio
- `Mesa.capacidade` > 0.
- `Mesa.status` aceita somente `LIVRE` ou `OCUPADA`.
- `ItemCardapio.preco` >= 0.
- `ItemPedido.quantidade` > 0.
- `ItemPedido.preco_unitario` >= 0.
- `Categoria.nome` não pode ser vazio.

## 4. Regras de negócio

### RI-01 — Cálculo da conta
O total de um pedido é `SUM(quantidade × preco_unitario)` em seus itens. O total da mesa/atendimento é a soma dos pedidos daquele atendimento.

### RI-02 — Mesa ocupada
Só pode ser criado pedido quando a mesa vinculada ao atendimento estiver com status `OCUPADA`.

### RI-03 — Preço no momento do pedido
Ao inserir `ItemPedido`, copiar o preço vigente de `ItemCardapio.preco` para `ItemPedido.preco_unitario`. Alterações futuras no cardápio não modificam o preço histórico.

## 5. Regras adicionais da proposta
- Todo pedido deve pertencer a um atendimento.
- Todo atendimento deve pertencer a uma mesa.
- Uma mesa não deve ter mais de um atendimento aberto ao mesmo tempo (`fim_atendimento` nulo).
- Ao encerrar atendimento, registrar `fim_atendimento` e atualizar o status da mesa para `LIVRE`.

## 6. Implementação
As validações condicionais (status da mesa e cópia do preço) exigem lógica na aplicação, transação ou mecanismo equivalente no banco; não são garantidas apenas por PK/FK/CHECK.
