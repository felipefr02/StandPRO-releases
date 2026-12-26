## v2.2.25.135 (2026-12-26) — Acertos nas compras, na entrada de material, nas ordens e no quadro de pedidos

### Compras

- Entrada de material: quando o servidor não responde, o programa avisa quais itens ficaram na unidade do estoque. Um clique na unidade de uma linha lê de novo todos os que faltaram e deixa escolher a caixa. Vale também para a nota fiscal: a linha que ainda está como veio na nota entra convertida. Antes, o item entrava em unidade sem avisar e não dava para trocar.
- Pedido de compra feito de uma solicitação: o último preço de cada item entra como sugestão, como no site. Antes, os preços ficavam em zero.
- Pedido de compra em dólar ou outra moeda: a linha nova também recebe o último preço do item, quando ele está na mesma moeda.
- Pedido de compra e Entrada de material: o preço sugerido aparece em vermelho até ser confirmado ou trocado. Antes, saía na cor normal.
- Pedido de compra: ao trocar a moeda, o último preço sugerido que ainda está em vermelho sai, para ser preenchido na moeda nova. O preço digitado ou confirmado fica. Antes, R$ 60,00 virava $60.00.
- Pedido de compra com todos os preços em zero e com desconto: o Salvar avisa. Antes, gravava o total negativo.

### Ordem de serviço e ordem de produção

- Registro da O.S. aberto pela lista de pendências: se outra pessoa alterou a ordem depois que ele foi aberto, o Salvar avisa e não grava por cima. Antes, gravava os valores antigos por cima, sem avisar.
- O.S. e O.P.: quando outra pessoa alterou a ordem que está aberta, a mensagem do Salvar diz isso e pede para abrir de novo. Antes, falava de lotes e números de série.
- O.S. e O.P.: a alteração que outra pessoa salva enquanto a janela está abrindo também é percebida.

### Pedido de venda

- Quadro de pedidos: quando o cartão anda com campos preenchidos em "O que falta para mover", o pedido que já estava aberto em outra janela é aberto de novo com esses valores. Antes, ficava com os valores antigos, e o próximo Salvar era recusado. Se houver algo por salvar, a janela não muda.

### Cadastros

- Item do estoque: a foto escolhida só vai para a pasta de fotos ao salvar. Antes, quem desistia deixava lá uma foto sem dono.
- Item do estoque: fechar a janela com só a foto escolhida pergunta se quer salvar. Antes, a foto se perdia sem aviso.
- Item do estoque, Equipamentos, Especificação, Recurso, Máquina nova e POP abertos só para consulta: as setas e a roda do mouse não mudam mais os números.
