# Decisões de Modelagem — MesaFácil

**Grupo:** 03 — MesaFácil | **Versão:** 1.1

## 1. Entidades principais
Foram definidas cinco entidades principais, sem contar a associativa:
1. `Mesa`: representa as mesas do salão.
2. `Categoria`: classifica os itens do cardápio.
3. `ItemCardapio`: representa os produtos disponíveis no cardápio.
4. `Atendimento`: representa o período de utilização de uma mesa.
5. `Pedido`: representa uma solicitação feita durante um atendimento.

`ItemPedido` é a entidade/tabela associativa que resolve o relacionamento N:N entre `Pedido` e `ItemCardapio`.

## 2. Entidade dependente (fraca): Pedido
`Pedido` é fraca em relação a `Atendimento`, pois não existe sem um atendimento associado. Sua identificação também depende da chave de `Atendimento`.

A chave parcial é `numero_pedido`, que identifica o pedido somente dentro de um atendimento. Assim, a PK de `Pedido` é composta por (`id_atendimento`, `numero_pedido`). O campo `id_atendimento` também é FK obrigatória para `Atendimento`. Dessa forma, a identificação fraca está representada pela chave composta, e não por um identificador global independente.

## 3. Relacionamento N:N e associativa
Um pedido pode conter vários itens do cardápio, e um mesmo item pode aparecer em pedidos diferentes. Esse N:N é resolvido por `ItemPedido`, que guarda `quantidade` e `preco_unitario`. Sua PK é (`id_atendimento`, `numero_pedido`, `codigo_item`).

## 4. Atributo multivalorado
`Pedido.itens` é multivalorado no modelo conceitual porque um pedido pode incluir vários itens. No modelo lógico, os valores são representados pelas linhas correspondentes em `ItemPedido`.

## 5. Atributo derivado
`Pedido.valor_total` é derivado: soma de `quantidade × preco_unitario` para todos os itens do pedido. Não é armazenado como coluna física para evitar divergência entre o total e os itens registrados.

## 6. Categoria
A narrativa informa que cada item do cardápio possui uma categoria. `Categoria` foi promovida a entidade para permitir cadastro e reutilização. Uma categoria pode classificar vários itens; cada item pertence a uma categoria.

## 7. Preservação do preço histórico
`ItemCardapio.preco` representa o preço atual. `ItemPedido.preco_unitario` guarda o preço vigente no momento em que o item foi incluído. Alterações posteriores no cardápio não alteram pedidos anteriores.

## 8. Situação da mesa
`Mesa.status` admite `LIVRE` e `OCUPADA`. Antes de registrar um pedido, o sistema verifica se a mesa do atendimento está `OCUPADA`.

## 9. Limites e premissas
A narrativa não define funcionários, clientes, pagamentos ou formas de pagamento; essas entidades não foram acrescentadas. `Atendimento` e seus atributos temporais são uma proposta para representar o contexto mencionado no cenário.
