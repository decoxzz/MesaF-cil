# Decisões de Modelagem — MesaFácil

**Grupo:** 03 — MesaFácil | **Versão:** 1.0

## 1. Entidades
Foram consideradas cinco entidades principais, sem contar a associativa:
1. `Mesa`: mesa do salão.
2. `Categoria`: classificação dos itens.
3. `ItemCardapio`: item disponível no cardápio.
4. `Atendimento`: período de utilização de uma mesa.
5. `Pedido`: solicitação realizada durante um atendimento.

`ItemPedido` é a entidade/tabela associativa que resolve o N:N entre `Pedido` e `ItemCardapio`.

## 2. Entidade dependente (fraca)
`Pedido` foi tratado como dependente de `Atendimento`: um pedido só existe dentro de um atendimento e deve referenciar um atendimento válido. No modelo lógico, a dependência é representada pela FK obrigatória `id_atendimento`.

**Ressalva:** a narrativa diz que os pedidos são feitos durante o atendimento, mas não define a entidade Atendimento nem seus atributos. A equipe a propõe para explicitar esse contexto. Para uma entidade fraca em sentido estrito, pode-se adotar uma chave parcial (número sequencial do pedido dentro do atendimento) combinada com a chave de Atendimento. Esta versão usa `id_pedido` como identificador global e representa dependência por existência/FK; a equipe deve confirmar se o professor exige identificação fraca estrita.

## 3. Relacionamento N:N
Um pedido contém vários itens e o mesmo item pode aparecer em pedidos diferentes. O relacionamento N:N é resolvido por `ItemPedido`, que guarda `quantidade` e `preco_unitario`.

## 4. Atributo multivalorado
`Pedido.itens` é multivalorado no modelo conceitual, pois o pedido pode incluir vários itens. No modelo lógico, ele é normalizado em `ItemPedido`.

## 5. Atributo derivado
`Pedido.valor_total` é calculado por `Σ (quantidade × preco_unitario)`. Não é armazenado nesta versão para evitar divergência entre o total e os itens do pedido.

## 6. Categoria
A narrativa informa que os itens possuem categoria. A categoria foi promovida a entidade para evitar repetir o nome da categoria em vários itens. Uma categoria classifica vários itens; cada item pertence a uma categoria.

## 7. Preço histórico
`ItemCardapio.preco` representa o preço atual. `ItemPedido.preco_unitario` preserva o preço cobrado no momento do pedido, evitando que uma alteração futura no cardápio mude pedidos antigos.

## 8. Status da mesa
`Mesa.status` aceita `LIVRE` ou `OCUPADA`. Antes de incluir pedido, o sistema verifica se a mesa do atendimento está `OCUPADA`.

## 9. Limites
A narrativa não define funcionários, clientes, pagamentos ou formas de pagamento; essas estruturas não foram inventadas. Os campos temporais e a entidade `Atendimento` são propostas e devem ser aprovadas pela equipe.
