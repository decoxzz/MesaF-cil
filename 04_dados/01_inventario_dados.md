# Inventário de Dados — MesaFácil

**Grupo:** 03 — MesaFácil | **Versão:** 1.1

## Entidades e atributos

| Entidade | Atributos | Identificador |
|---|---|---|
| `Mesa` | `numero_mesa`, `capacidade`, `status` | `numero_mesa` |
| `Categoria` | `id_categoria`, `nome` | `id_categoria` |
| `ItemCardapio` | `codigo_item`, `descricao`, `preco`, `id_categoria` | `codigo_item` |
| `Atendimento` | `id_atendimento`, `numero_mesa`, `inicio_atendimento`, `fim_atendimento` | `id_atendimento` |
| `Pedido` (fraca) | `id_atendimento`, `numero_pedido`, `data_hora_pedido` | (`id_atendimento`, `numero_pedido`) |
| `ItemPedido` (associativa) | `id_atendimento`, `numero_pedido`, `codigo_item`, `quantidade`, `preco_unitario` | (`id_atendimento`, `numero_pedido`, `codigo_item`) |

## Atributos multivalorado e derivado
- **Multivalorado — `Pedido.itens`:** um pedido pode conter vários itens do cardápio. No modelo lógico, cada ocorrência é representada por uma linha em `ItemPedido`.
- **Derivado — `Pedido.valor_total`:** soma de `quantidade × preco_unitario` dos itens do pedido. Não é armazenado como coluna física nesta versão.

## Identificação da entidade fraca
`Pedido` depende de `Atendimento` para existir e para ser identificado. `numero_pedido` é uma chave parcial, única somente dentro do mesmo atendimento. Por isso, a PK de `Pedido` é (`id_atendimento`, `numero_pedido`), e `id_atendimento` também é FK para `Atendimento`.

## Premissas de modelagem
1. A narrativa menciona pedidos feitos durante o atendimento, mas não detalha os atributos de `Atendimento`; a entidade foi proposta para representar o período de utilização da mesa.
2. `inicio_atendimento`, `fim_atendimento` e `data_hora_pedido` são atributos propostos para registrar o período e a ordem temporal.
3. Um atendimento pode possuir vários pedidos.
4. A PK de `ItemPedido` impede repetir o mesmo código de item em linhas separadas dentro do mesmo pedido; a quantidade representa várias unidades.
5. `Categoria` foi modelada como entidade para evitar repetir o nome da categoria em cada item.
