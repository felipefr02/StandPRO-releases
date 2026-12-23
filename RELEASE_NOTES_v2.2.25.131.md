## v2.2.25.131 (2026-12-22) — Tarefas, E-mail, Histórico do cliente, automações com condições em linhas, listas que sobem e descem e Sugestão de compra renovada

### Tarefas

- Menu Checklist › "Tarefas": a lista das tarefas da empresa, com quem responde, o prazo e a situação, para quem tem a permissão "Tarefas" (no começo, igual à de "Lembretes").
- Janela da tarefa: descrição, pessoas, prazo, situação, comentários com anexos e o registro ligado (O.S., O.P., pedido de venda, cliente, não conformidade, CAPA ou reclamação).
- "Atividades e prazos" da O.S., da O.P. e do Pedido de venda abrem na mesma janela da tarefa.
- Avisos de tarefa: o "Abrir" abre a tarefa.

### E-mail

- Item "E-mail" no menu, para as empresas em que a caixa de e-mail está liberada: as mensagens das caixas da empresa para ler dentro do programa, com o número de não lidas no menu.
- Janela "Caixas de e-mail": liga e desliga as caixas da empresa e escolhe quem lê cada uma.

### Histórico do cliente

- Ordem de serviço: botão "🕘 Histórico do cliente" ao lado do "Ver cliente", com os equipamentos do cliente e tudo o que ele já fez, do mais novo ao mais antigo (O.S., pedidos de venda, O.P., propostas, reclamações, recall, saídas, máquinas novas e documentos).
- Cadastro do cliente: o mesmo "🕘 Histórico do cliente" no alto, depois do "🔗 Vínculos".
- Janela do histórico: filtros, busca, "Só o equipamento desta O.S.", abrir o registro por cima, "Imprimir / PDF" e "Planilha"; cada pessoa vê só as partes a que tem acesso.

### Automações e Kanban

- Automações entre etapas e requisitos do Guia: as condições E / OU ficam no próprio cartão, uma por linha (Campo, Comparação, Valor e ×), com "+ Condição" e "+ Grupo E / OU", e só aparecem com a caixa "Executar somente quando as condições forem atendidas" marcada.
- Automações da O.S. e da O.P.: nova ação "Avisar e mover o cartão para uma etapa".
- Automações: aviso amarelo quando outra automação ligada da mesma etapa também move o cartão para outro lugar.
- Busca do Kanban com duas ou mais palavras: mostra primeiro os cartões que têm as palavras juntas num mesmo campo; se nenhum tiver, procura como antes.
- Ordem aberta: o tempo na etapa é o mesmo do cartão do Kanban, com as vezes anteriores somadas.
- Indicadores do Kanban: escolher um cartão abre a ordem por cima, e os Indicadores continuam abertos atrás.

### Listas: subir e descer

- Janelas com lista de itens: a linha escolhida sobe e desce pelas setas, com Alt+↑ e Alt+↓ ou arrastando com o mouse; Esc desiste do arraste.
- "Primeiro" e "Último" junto das setas na Estrutura do produto, na O.P., na O.S., na Lista de peças da máquina e nas Etapas do fluxo.
- O mesmo nas Colunas da lista, no Exportar, nos Campos do cartão e nos lotes escolhidos da Saída de lote.
- Lista de peças da máquina: dá para incluir, excluir, mudar de lugar e mudar a "Quantidade" e o "Item crítico" das peças; a peça nova entra com quantidade 1.
- Item do estoque: ao mudar uma característica de lugar, o "Nº" acompanha a posição.
- Exportar planilha: "＋ Adicionar campo…" põe na planilha campos que não estão nas colunas da lista, sem mudar a lista.

### Compras

- Pedido de compra › "Sugestão de compra": a mesma janela da Solicitação de compra, com todos os itens e a coluna "Fornecedores", sem o campo Fornecedor.
- Ao incluir itens de fornecedores diferentes no pedido, o programa pergunta "De qual fornecedor é este pedido?"; os itens dos outros continuam na sugestão para o próximo pedido.
- Sugestão de compra: o código e a descrição abrem o Item do estoque por cima e, ao fechar, só aquela linha é atualizada.
- Sugestão de compra aberta: continua aberta, com as marcas, no primeiro Salvar da Solicitação ou do Pedido de compra.

### Produção, estrutura e serviço

- O.S. e O.P.: a mesma mensagem ao criar e ao editar, com o número (por exemplo "✓ Ordem de serviço 26/26 salva.").
- O.P.: o campo do produto se chama "Produto (item do estoque)" e a janela de escolha "📋 Selecionar produto".
- Registro da O.P. sem estrutura: o modelo, a versão e o registro da ANVISA vêm do item do estoque.
- O.P. e O.S.: faixa amarela no alto quando há uma investigação de calibração aberta que atinge a ordem, com "↗ Abrir a investigação".
- Estrutura do produto › "📜 Versões": "🔀 Comparar com a anterior" e "📄 Exportar PDF".
- Ajustes: caixa para a especificação técnica nova nascer como Rascunho.

### Qualidade

- Rastreio reverso: "⬇ Exportar" para planilha e "Preparar recall com estas unidades", que abre um recall novo com as entregas a clientes (nada é gravado até salvar).
- Recall: avisa quando as unidades são de mais de um produto.
- Reclamação de cliente: quem não tem acesso à Tecnovigilância vê se existe ou não uma, e o aviso vem antes da assinatura.
- Vigilância pós-mercado: Descrição, Data planejada e Responsável aparecem sempre com o " *" de obrigatório.
- Inspeção de recebimento já decidida e sem não conformidade: não abre uma não conformidade nova e avisa o motivo.

### Alto das telas, menu e cópia de segurança

- "Ações ▾" no alto das telas: os botões de salvar (como "Salvar regras") ficam sempre à mostra, fora da lista.
- Menu encolhido: aparece só o ícone em qualquer computador (antes sobrava a escrita dos botões em computadores sem a letra do Office).
- Resumo da cópia de segurança: usa os dados do servidor.
