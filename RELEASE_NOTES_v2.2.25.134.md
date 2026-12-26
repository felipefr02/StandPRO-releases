## v2.2.25.134 (2026-12-25) — Etapa no Pedido de venda aberto e aviso de que outra pessoa alterou

### Quando duas pessoas mexem no mesmo registro

- DHF, RMF, Riscos, Revisões de risco, Modelos do produto e POP: se outra pessoa salvou o registro depois que a ficha foi aberta, o Salvar avisa e não grava por cima. Antes, gravava por cima sem avisar.
- Aprovar um Risco ou um POP, tornar um POP obsoleto, liberar o produto e assinar a rotulagem do modelo: o programa confere se a ficha está em dia antes de pedir a senha.
- Modelo de campos: a versão conferida ao salvar é lida antes do resto da tela, e a alteração de outra pessoa não é desfeita.
- POP: quando o Salvar é recusado, o Abrir continua mostrando o arquivo que está guardado no POP. Antes, mostrava o arquivo novo, que não tinha sido salvo.
- POP: com o arquivo guardado aberto em outro programa, o Salvar avisa e para. Antes, dizia que salvou e enviava o arquivo antigo.

### Pedido de venda

- A etapa do quadro muda com o pedido aberto, no próprio campo "Status (Kanban)", como na O.S. e na O.P. O que falta para a etapa aparece antes de mover.
- Se outra pessoa salvou o pedido depois que ele foi aberto, o Salvar avisa e não grava por cima. Antes, gravava por cima sem avisar.
- Data do contrato, da entrega e do treinamento em branco abrem em branco e continuam em branco. Antes, abriam com a data de hoje, e o Salvar gravava essa data.
- Quadro de pedidos: quando o servidor não responde ao mover, a mensagem fala do pedido, e não da ordem.

### Tarefas

- Quem é mencionado num comentário continua acompanhando a tarefa, mesmo se outra pessoa salvar uma janela que já estava aberta.
- Tarefa concluída por outra pessoa com a janela aberta: os botões certos aparecem, e um aviso mostra o que você tinha digitado e não entrou.
- Tarefa que espera a aprovação de quem criou: Aceitar, Devolver e Salvar funcionam com o que estava digitado.
- O aviso do checklist lista só os itens que você mexeu.
- Comentário lido pelo quadro do projeto deixa de aparecer como novo no cartão.

### Compras

- Cotação de compra, tela nova em Compras: anota o preço de vários fornecedores, compara lado a lado e gera um pedido de compra para cada fornecedor vencedor. O comparativo pode ser impresso.
- Solicitação de compra: o botão "Cotar" abre a cotação já com os itens dela. Enquanto há cotação, a solicitação mostra "Em cotação" e fica só para consulta.
- Pedido de compra gerado pela cotação: abre preenchido e mostra de qual cotação veio. Fornecedor, itens e quantidades ficam presos; o preço pode mudar.
- Pedido de compra com desconto: abre com o desconto e os totais que foram salvos, também na cópia e no pedido feito pelo site. Antes, aparecia um aviso errado de desconto maior que o total, tudo virava zero, e o Salvar gravava assim.
- Pedido de compra: o Desconto mostra os centavos, e o programa avisa quando ele fica maior que a soma dos itens, também em dólar e ao salvar. Antes, o total negativo era gravado.
- Pedido de compra aberto só para consulta: as setas do Desconto não mudam mais o valor.
- Quantidade comprada em caixa, no Pedido, na Solicitação e na Sugestão de compra: passar pela célula não mostra mais "Quantidade inválida" com o número certo.
- Pedido e Solicitação de compra: quando o servidor não responde, o programa avisa quais itens ficaram na unidade do estoque. Um clique na unidade da linha lê de novo e deixa escolher a caixa. Antes, o item entrava em unidade sem avisar e não dava para trocar.
- Pedido de compra: trocar o item da linha mantém o preço digitado com todas as casas. Antes, 0,0125 podia virar 0,01.
- Pedido de compra: o último preço do item entra com as 4 casas do cadastro. Antes, 0,0375 entrava como 0,04.

### Saída de material

- Saída salva: "↩ Devolver material" registra o que sobrou, com o motivo. O material volta ao estoque, para o mesmo depósito, lote e número de série, ou é dado como perda. A janela mostra o que já foi devolvido, por quem e quando.
- O.P. e O.S. salvas: "↩ Devolução de material" pede a devolução das peças que sobraram, com o motivo. O pedido aparece nas Pendências da Saída, onde o botão "Devolver" abre a janela com a quantidade pedida.
- Histórico do lote e do número de série: a ficha mostra "↩ Devoluções (N)" quando houve devolução.
- Saída já salva e aberta pela lista: o tipo de uso continua o que foi gravado, e o Salvar funciona na Saída de uma O.P. ou de uma O.S. Antes, o tipo virava "Uso geral" e a alteração era recusada.

### Novos campos

- Data que não existe, como 31/11/2026, não é mais gravada: o Salvar avisa o nome do campo e para.
