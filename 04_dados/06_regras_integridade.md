# Regras de Integridade — MesaFácil

**Grupo:** 03 — MesaFácil | **Versão:** 1.1

## 1. Integridade de entidade (PKs)
- `Mesa`: `numero_mesa`.
- `Categoria`: `id_categoria`.
- `ItemCardapio`: `codigo_item`.
- `Atendimento`: `id_atendimento`.
- `Pedido`: (`id_atendimento`, `numero_pedido`).
- `ItemPedido`: (`id_atendimento`, `numero_pedido`, `codigo_item`).

A chave composta de `Pedido` implementa a identificação da entidade fraca: `numero_pedido` é único dentro do atendimento, não necessariamente em todo o restaurante.

## 2. Integridade referencial (FKs)
- `ItemCardapio.id_categoria` referencia `Categoria.id_categoria`.
- `Atendimento.numero_mesa` referencia `Mesa.numero_mesa`.
- `Pedido.id_atendimento` referencia `Atendimento.id_atendimento`.
- `ItemPedido.(id_atendimento, numero_pedido)` referencia conjuntamente `Pedido.(id_atendimento, numero_pedido)`.
- `ItemPedido.codigo_item` referencia `ItemCardapio.codigo_item`.

A FK composta de `ItemPedido` deve ser declarada em conjunto e na mesma ordem da PK de `Pedido`.

## 3. Restrições de domínio
- `Mesa.capacidade` > 0.
- `Mesa.status` aceita somente `LIVRE` ou `OCUPADA`.
- `ItemCardapio.preco` >= 0.
- `ItemPedido.quantidade` > 0.
- `ItemPedido.preco_unitario` >= 0.
- `Categoria.nome` não pode ser vazio.

## 4. Regras de negócio
### RI-01 — Cálculo da conta
O total de um pedido é a soma de `quantidade × preco_unitario` em suas linhas de `ItemPedido`. O total da mesa/atendimento é a soma dos totais dos pedidos daquele atendimento.

### RI-02 — Mesa ocupada
Só pode ser criado pedido quando a mesa associada ao atendimento estiver com status `OCUPADA`.

### RI-03 — Preço no momento do pedido
Ao inserir `ItemPedido`, o sistema copia o preço vigente de `ItemCardapio.preco` para `ItemPedido.preco_unitario`. Alterações futuras no cardápio não modificam o preço histórico.

## 5. Restrições adicionais propostas
- Todo pedido deve pertencer a exatamente um atendimento.
- Todo atendimento deve pertencer a exatamente uma mesa.
- Um atendimento encerrado (`fim_atendimento` preenchido) não deve receber novos pedidos.
- Uma mesa não deve possuir mais de um atendimento aberto ao mesmo tempo.
- Ao encerrar atendimento, registrar `fim_atendimento` e atualizar o status da mesa para `LIVRE`.

Essas restrições adicionais são propostas para completar o funcionamento do cenário; não são regras explícitas adicionais do edital.

## 6. Implementação
As verificações de status da mesa, atendimento aberto e cópia do preço histórico exigem lógica na aplicação, transação ou mecanismo equivalente no banco. PK, FK e CHECK, isoladamente, não garantem todas essas condições.
