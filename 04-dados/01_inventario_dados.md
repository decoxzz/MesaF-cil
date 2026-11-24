# Inventário de Dados — MesaFácil

**Grupo:** 03 — MesaFácil | **Versão:** 1.0

## Entidades e atributos

| Entidade | Atributos propostos | Identificador |
|---|---|---|
| `Mesa` | `numero_mesa`, `capacidade`, `status` | `numero_mesa` |
| `Categoria` | `id_categoria`, `nome` | `id_categoria` |
| `ItemCardapio` | `codigo_item`, `descricao`, `preco`, `id_categoria` | `codigo_item` |
| `Atendimento` | `id_atendimento`, `numero_mesa`, `inicio_atendimento`, `fim_atendimento` | `id_atendimento` |
| `Pedido` | `id_pedido`, `id_atendimento`, `data_hora_pedido` | `id_pedido` |
| `ItemPedido` | `id_pedido`, `codigo_item`, `quantidade`, `preco_unitario` | (`id_pedido`, `codigo_item`) |

## Atributos multivalorado e derivado
- **Multivalorado conceitual:** `Pedido.itens`, pois um pedido pode conter vários itens. No modelo lógico, esse conjunto é resolvido pela tabela associativa `ItemPedido`, não por uma lista em uma coluna.
- **Derivado:** `Pedido.valor_total`, calculado pela soma de `quantidade × preco_unitario` dos itens daquele pedido. Não é armazenado como coluna física nesta versão.

## Premissas a validar
1. A narrativa não detalha datas/horários; `inicio_atendimento`, `fim_atendimento` e `data_hora_pedido` são atributos propostos.
2. A proposta permite vários pedidos durante um atendimento.
3. A chave composta de `ItemPedido` permite uma ocorrência de cada item por pedido; a quantidade registra unidades.

`Atendimento` foi acrescentada para representar o período em que a mesa está sendo utilizada. `Pedido` depende de um atendimento existente. Ver `03_decisoes_modelagem.md`.
