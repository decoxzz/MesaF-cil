# Dicionário de Dados — MesaFácil

**Grupo:** 03 — MesaFácil | **Versão:** 1.1

Os tipos abaixo são sugestões para um SGBD relacional.

## `Mesa`
| Campo | Tipo sugerido | Chave | Obrigatório | Descrição |
|---|---|---|---|---|
| `numero_mesa` | INTEGER | PK | Sim | Número identificador da mesa |
| `capacidade` | INTEGER | — | Sim | Quantidade máxima de pessoas |
| `status` | VARCHAR(10) | — | Sim | `LIVRE` ou `OCUPADA` |

## `Categoria`
| Campo | Tipo sugerido | Chave | Obrigatório | Descrição |
|---|---|---|---|---|
| `id_categoria` | INTEGER | PK | Sim | Identificador da categoria |
| `nome` | VARCHAR(60) | UNIQUE | Sim | Nome da categoria |

## `ItemCardapio`
| Campo | Tipo sugerido | Chave | Obrigatório | Descrição |
|---|---|---|---|---|
| `codigo_item` | INTEGER | PK | Sim | Código identificador do item |
| `descricao` | VARCHAR(120) | — | Sim | Descrição do item |
| `preco` | DECIMAL(10,2) | — | Sim | Preço atual do cardápio |
| `id_categoria` | INTEGER | FK | Sim | Categoria do item |

## `Atendimento`
| Campo | Tipo sugerido | Chave | Obrigatório | Descrição |
|---|---|---|---|---|
| `id_atendimento` | INTEGER | PK | Sim | Identificador do atendimento |
| `numero_mesa` | INTEGER | FK | Sim | Mesa associada |
| `inicio_atendimento` | DATETIME | — | Sim | Início do atendimento (proposto) |
| `fim_atendimento` | DATETIME | — | Não | Encerramento (proposto) |

## `Pedido` — entidade fraca
| Campo | Tipo sugerido | Chave | Obrigatório | Descrição |
|---|---|---|---|---|
| `id_atendimento` | INTEGER | PK/FK | Sim | Atendimento ao qual o pedido pertence |
| `numero_pedido` | INTEGER | PK parcial | Sim | Número do pedido dentro do atendimento |
| `data_hora_pedido` | DATETIME | — | Sim | Momento em que o pedido foi registrado (proposto) |

**PK composta:** (`id_atendimento`, `numero_pedido`). `numero_pedido` não é globalmente único; depende do atendimento.

## `ItemPedido` — tabela associativa
| Campo | Tipo sugerido | Chave | Obrigatório | Descrição |
|---|---|---|---|---|
| `id_atendimento` | INTEGER | PK/FK | Sim | Parte da referência ao pedido |
| `numero_pedido` | INTEGER | PK/FK | Sim | Parte da referência ao pedido |
| `codigo_item` | INTEGER | PK/FK | Sim | Item de cardápio incluído |
| `quantidade` | INTEGER | — | Sim | Quantidade solicitada |
| `preco_unitario` | DECIMAL(10,2) | — | Sim | Preço vigente no momento do pedido |

**PK composta:** (`id_atendimento`, `numero_pedido`, `codigo_item`). A FK composta (`id_atendimento`, `numero_pedido`) referencia `Pedido`; `codigo_item` referencia `ItemCardapio`.

## Atributo derivado
`Pedido.valor_total` não é coluna física. É calculado por `SUM(quantidade × preco_unitario)` nas linhas de `ItemPedido` do pedido identificado pela PK composta.
