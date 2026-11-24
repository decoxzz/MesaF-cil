# MesaFácil — Pedidos de Restaurante

## Sobre o projeto
Projeto da Unidade 3 da disciplina Requisitos, Modelagem e Análise de Dados. O cenário representa um restaurante que controla cardápio, mesas e pedidos feitos durante o atendimento.

## Equipe — Grupo 03
- André Gonzato Paz
- Lucas Cagneti
- Gabriel Antonio
- Pedro Goul

## Navegação
Os artefatos detalhados estão em `04-dados/`:
- `00_catalogo_rn.md`: regras de negócio.
- `01_inventario_dados.md`: entidades, atributos e identificadores.
- `02_modelo_conceitual_v1.pdf` e `02_modelo_conceitual_v1.drawio`: diagrama conceitual (PDF e editável).
- `03_decisoes_modelagem.md`: justificativas e premissas.
- `04_modelo_logico_v1.pdf` e `04_modelo_logico_v1.drawio`: modelo relacional (PDF e editável).
- `05_dicionario_dados_v1.md`: tabelas e campos.
- `06_regras_integridade.md`: restrições e validações.

## Premissas
`Atendimento` foi proposta para representar a visita/permanência de uma mesa, embora a narrativa não detalhe seus atributos. `Pedido` depende de um atendimento. O atributo conceitual multivalorado `itens` é resolvido pela associativa `ItemPedido`. O total é derivado dos preços unitários registrados e das quantidades. Consulte `03_decisoes_modelagem.md` para as justificativas e limitações.

**Projeto acadêmico — Grupo 03 — MesaFácil**
