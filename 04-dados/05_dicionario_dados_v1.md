# Dicionário de Dados — MesaFácil

**Grupo:** 03 — MesaFácil | **Versão:** 1.0

## `Mesa`
| Campo | Tipo sugerido | Chave | Obrigatório | Descrição |
|---|---|---|---|---|
| `numero_mesa` | INTEGER | PK | Sim | Número identificador da mesa |
| `capacidade` | INTEGER | — | Sim | Capacidade de pessoas |
| `status` | VARCHAR(10) | — | Sim | `LIVRE` ou `OCUPADA` |

## `Categoria`
| Campo | Tipo sugerido | Chave | Obrigatório | Descrição |
|---|---|---|---|---|
| `id_categoria` | INTEGER | PK | Sim | Identificador da categoria |
| `nome` | VARCHAR(60) | UNIQUE | Sim | Nome da categoria |

## `ItemCardapio`
| Campo | Tipo sugerido | Chave | Obrigatório | Descrição |
|---|---|---|---|---|
| `codigo_item` | INTEGER | PK | Sim | Código do item |
| `descricao` | VARCHAR(120) | — | Sim | Descrição do item |
| `preco` | DECIMAL(10,2) | — | Sim | Preço atual |
| `id_categoria` | INTEGER | FK | Sim | Categoria do item |

## `Atendimento`
| Campo | Tipo sugerido | Chave | Obrigatório | Descrição |
|---|---|---|---|---|
| `id_atendimento` | INTEGER | PK | Sim | Identificador do atendimento |
| `numero_mesa` | INTEGER | FK | Sim | Mesa relacionada |
| `inicio_atendimento` | DATETIME | — | Sim | Início (proposto) |
| `fim_atendimento` | DATETIME | — | Não | Encerramento (proposto) |

## `Pedido`
| Campo | Tipo sugerido | Chave | Obrigatório | Descrição |
|---|---|---|---|---|
| `id_pedido` | INTEGER | PK | Sim | Identificador do pedido |
| `id_atendimento` | INTEGER | FK | Sim | Atendimento relacionado |
| `data_hora_pedido` | DATETIME | — | Sim | Momento do pedido (proposto) |

`valor_total` é derivado e calculado a partir dos itens; não é coluna física nesta versão.

## `ItemPedido`
| Campo | Tipo sugerido | Chave | Obrigatório | Descrição |
|---|---|---|---|---|
| `id_pedido` | INTEGER | PK/FK | Sim | Pedido relacionado |
| `codigo_item` | INTEGER | PK/FK | Sim | Item de cardápio |
| `quantidade` | INTEGER | — | Sim | Quantidade solicitada |
| `preco_unitario` | DECIMAL(10,2) | — | Sim | Preço vigente no momento do pedido |

## Cardinalidades
- `Categoria` 1:N `ItemCardapio`.
- `Mesa` 1:N `Atendimento`.
- `Atendimento` 1:N `Pedido`.
- `Pedido` 1:N `ItemPedido`.
- `ItemCardapio` 1:N `ItemPedido`.
- `Pedido` N:N `ItemCardapio`, resolvido por `ItemPedido`.
