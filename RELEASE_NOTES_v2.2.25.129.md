## v2.2.25.129 (2026-12-01) — Etiqueta UDI e Reabrir na O.P., Estrutura do produto com revisão, cadastros sem sair da tela, Vínculos em mais fichas e Salvar recusado sem perder o digitado

### Ordens de produção e serviço

- O.P.: botão "🏷️ Etiqueta UDI" no alto (também na ordem concluída) abre a janela com as máquinas da ordem e a situação da etiqueta de cada uma: "Impressa", "Falta imprimir" ou "Dados mudaram: reimprimir".
- Janela "Etiqueta UDI": mostra o modelo, o código GS1, a classe e se a etiqueta é obrigatória; quando o código GS1 do modelo falta ou não serve, aparece "Abrir o Modelo do produto".
- Janela "Etiqueta UDI": "🖨️ Imprimir as que faltam", "🖨️ Imprimir marcadas", "📄 Salvar PDF" e "Cópias por máquina"; depois de imprimir, pergunta "As etiquetas saíram certas?" e só então guarda a impressão na ordem.
- Janela "Etiqueta UDI": a ordem sem data de fabricação pede a data, que vai para a ordem e para a etiqueta (não aceita data depois de hoje).
- O.P.: o "Conferir e concluir" avisa quais máquinas obrigadas ainda estão sem a etiqueta UDI, com "Concluir mesmo assim" ou "Voltar" (a Liberação da Qualidade só libera a máquina com a etiqueta impressa).
- Etiqueta UDI do Modelo do produto: o mesmo desenho de 60 × 40 mm da O.P., com o campo "Data de fabricação", a validade desmarcada ao abrir e o "Salvar PDF" sem precisar da impressora "Microsoft Print to PDF".
- O.P. concluída ou fechada: botão "↩ Reabrir" no alto, só para administrador (o Master ou quem é do setor Administração); pede o motivo e a senha, e a ordem volta para "Planejamento", com o card na mesma coluna do Kanban e sem apagar nada.
- O.P. nova: a janela "Produtos acabados" ganhou "✚ Novo item do estoque", que abre o cadastro já como "04 - Produto acabado"; ao salvar, o produto já entra escolhido na ordem.
- O.S.: botão "👤 Novo cliente" no alto, como no Pedido de venda; o cliente novo já fica escolhido como proprietário.
- O.S. e O.P.: o "↗" em cada linha de "Equipamentos utilizados" abre o cadastro do instrumento; ao voltar, as marcas "Usar" continuam.
- Liberação da O.P.: a assinatura mostra o "Nº da ordem" (antes o número interno) e, quando nenhuma unidade pode ser liberada, o alto diz "Veja como está cada unidade desta ordem e o que falta para liberar as que continuam retidas.".
- Nova O.P. e Nova O.S.: quando o número da ordem não pode ser reservado, a tela avisa antes de fechar (antes fechava sem aviso).

### Estrutura do produto

- A situação aparece no título ("Em uso", "Vigente — revisão N" ou "Rascunho — revisão N"), com os botões "✅ Aprovar (tornar vigente)", que pede a assinatura, "✍️ Assinaturas", "📜 Versões" e, quando há rascunho, "Descartar rascunho".
- Estrutura vigente: alterar e salvar guarda o rascunho da nova revisão, e a revisão vigente continua valendo na produção até o rascunho ser aprovado.
- Salvar sem mudar nada numa estrutura vigente não cria rascunho.
- "📜 Versões": cada revisão aprovada com a data, quem aprovou e o número de linhas; escolher uma mostra o conteúdo guardado, só para ler, e a linha de cima diz se as versões estão íntegras.
- A janela de assinatura mostra "O que será aprovado": o produto, a revisão (e qual ela substitui) e as linhas da estrutura.
- Se outra pessoa aprovar, descartar ou salvar o rascunho com a tela aberta, ela fica só para consulta e pede para fechar e abrir a estrutura de novo.
- Lista de estruturas com as colunas "Revisão" e "Situação".
- "🧭 Abrir Itinerário" no alto abre as etapas por cima; sem etapa cadastrada, a busca da etapa oferece "Abrir Itinerário", e ao fechar a lista de etapas já vem atualizada.

### Cadastrar sem sair da tela

- Janela de escolha de item do estoque: "✚ Novo item do estoque" cadastra o item por cima e ele volta já escolhido (fica de fora na Saída de material, na Solicitação do estoque, no Gerar planilha e no Registro da O.S.).
- "+ Cadastrar modelo" ao lado do campo "Modelo do produto" no DHF, na Característica técnica, na Lista de peças, no Risco, no RMF, na Submissão, na Usabilidade e nas Validações de processo e de software; o modelo novo já fica escolhido, também no Dossiê regulatório.
- Entrada de material sem pedido: "✚ Novo fornecedor" ao lado do "↗" do fornecedor; o fornecedor novo já fica escolhido.
- Item do estoque: "✚ Novo fornecedor" no título da grade "Fornecedores deste item"; o fornecedor novo entra numa linha nova da grade.
- Reclamação: o "Novo cliente" e o "Ver cliente" não esvaziam mais o "Proprietário", e o cliente novo já fica escolhido.
- Leitura de armazenagem: a janela "Vincular não conformidade" ganhou "📋 Abrir não conformidade", que abre a NC já preenchida com a leitura e, ao salvar, ligada a ela.
- Avaliação de calibração: "🔗 Gerar CAPA" abre a CAPA já preenchida (origem "Equipamento de medição", tipo "Ação corretiva", setor "Assistência técnica" e o número da avaliação no "Controle externo"), e o número dela volta para o "Nº ação corretiva".
- Esses botões de cadastrar (e o "👤 Novo cliente" do Pedido de venda) só aparecem para quem tem acesso ao cadastro; com o plano sem o módulo, o clique mostra o aviso do plano.

### Vínculos

- "🔗 Vínculos" também na Não conformidade, no Recall, no Treinamento, na Submissão por mercado, no RMF, na Revisão de risco, no DHF, na Atividade e no Relatório de vigilância, na Avaliação de calibração, na Inspeção de recebimento, na Avaliação de fornecedor, na Distribuição de documentos, no Inventário cíclico e na Saída de material.
- Janela "Vínculos": os títulos dos grupos e o texto do alto não são mais cortados, o título do grupo aparece só na primeira linha dele e as colunas não mudam mais de ordem pelo cabeçalho (o "Abrir" chegava a abrir outra linha).
- Recall: "↗" da NC ou da CAPA de origem no alto do card "Origem" e a linha "Reclamação de origem" com "↗"; o recall que nasceu só da reclamação mostra ela como origem.
- Saída de material: na janela dos lotes, o "↗" de cada lote escolhido abre o registro de onde ele veio (entrada, O.P., lançamento ou transferência).
- Relatório de vigilância e Revisão de risco: botão "Ver registros contados" mostra os registros que entraram em cada número dos indicadores.
- Quando já existe mais de uma tecnovigilância ou recall, a pergunta diz "Abrir o mais recente" (antes "os que já existem"), que é o que o botão faz.
- Janelas de escolha de Mudança (ECN) e de Risco: a coluna "Situação" mostra o nome, não o código.

### Qualidade

- Ajustes › Empresa › "Não conformidade": caixa "Cobrar no fechamento da não conformidade: investigação, CAPA, aviso e nova inspeção", que só o Master altera.
- Reclamação: as regras do Salvar (como a Classificação PMS) e a falta de tecnovigilância numa reclamação "Reportável — ANVISA" são conferidas antes da assinatura, e nada é assinado à toa.
- Recall concluído fica todo travado, como no site ("Assinaturas", "Versões", "Exportar" e "Copiar dados" continuam), e o duplo clique na unidade não abre mais a edição.
- Recall: cancelar a assinatura da conclusão deixa o "Salvar" aceso e o fechar pergunta, em vez de mostrar "Concluído" como se estivesse gravado.
- Recall aberto ou cancelado: o Salvar que mantém a etapa não é mais recusado quando um campo do cabeçalho tem a regra "Perguntar".
- RMF: o Word ganhou as TAGs de linha {ITEM_COD}, {ITEM_PER}, {ITEM_NOT}, {ITEM_RES} e {ITEM_SIT}, uma linha por risco da grade "Riscos deste RMF", e elas aparecem no "Ver TAGs".
- Tecnovigilância e Submissão: a norma da notificação passa a ser "ANVISA RDC 67/2009" no relatório, na pergunta do "Exportar p/ Submissão" e no arquivo do NOTIVISA.
- Leitura de armazenagem: aceita temperatura a partir de -200 °C (antes -50 °C), e a NC aberta por ela mostra a origem "Leitura de armazenagem nº N" (antes "Sem vínculo").
- DHR por unidade: botão "Buscar por nº de série" no rodapé da lista abre a ficha com o cursor no campo da série, sem precisar marcar uma linha.
- Submissão regulatória por mercado: "Filtrar período" abaixo do filtro por modelo; a Situação continua contando todas as submissões.
- Validação de processo: os números da origem e da NC/CAPA só se escolhem pela lista (não aceitam mais digitação).
- Atividade de vigilância: "Copiar dados" só aparece depois de salvar; no plano sem a Qualidade, o Relatório de vigilância passa a mostrar o aviso do plano, como a Atividade.
- Lista de ações corretivas: o quadro "Detalhes" não cobre mais o "✕ Fechar".

### Estoque e compras

- Item do estoque: campo "Grau de impacto" ao lado do tipo, para escolher "Alto" ou "Baixo" (o item novo começa em "Alto"); no tipo "11 - Frete" fica "Frete", travado.
- Pedido de compra com entrada de material: datas, comprador, forma de pagamento, observações, moeda, desconto, Novos campos, descrição no fornecedor e valor unitário podem ser corrigidos; itens, quantidades, ordem dos itens e fornecedor continuam travados.
- Saída de material aberta pelo "Atender" da O.S. já vem ligada ao proprietário, com o "↗" do cliente.
- Histórico de lote e de número de série: caixa ao lado da busca para ver "Entradas e saídas", só "Entradas" ou só "Saídas".
- Transferência e Pedido de compra avisam quando os itens do estoque não carregam (antes a lista ficava vazia ou o item parecia não existir).

### Salvar e alterações não salvas

- Salvar recusado (campo que falta, regra não cumprida, assinatura cancelada) deixa o "Salvar" aceso e o fechar pergunta, em mais de 40 telas; na Auditoria interna, na Mudança (ECN) e no Risco, a assinatura cancelada com as informações já gravadas tira a marca, como no Recall.
- Depois de salvar, as listas abertas e o quadro do Kanban se atualizam em segundo plano: a janela não trava e, se a atualização falhar, nada some e não aparece caixa de erro.
- Janela de assinatura: quando não dá para conferir a autenticação em 2 fatores, nada é gravado (antes parte do registro já ficava salva).

### Janelas e textos

- Caixa de mensagem: a última linha não some mais, o texto longo rola e o título longo alarga a caixa.
- Janela de motivo: o tamanho segue o texto (rótulos e botões como "Revogar e salvar" não são mais cortados).
- Janela de assinatura: o resumo não é mais cortado em 180 letras (por exemplo, a lista das unidades na liberação por unidade).
- Histórico de Auditoria: as ações novas aparecem por extenso ("Estrutura aprovada", "Rascunho da estrutura salvo", "Especificação aprovada", "Assinatura não concluída", "Exclusão bloqueada pela retenção", "Ordem de produção reaberta", "Etiqueta UDI impressa"…).
- Histórico de Auditoria: o filtro de formulário não repete nomes ("Relatório PMS (antigo)", "Submissão Regulatória (arquivo exportado)" e "Submissão Regulatória por Mercado").
- Ajustes: "Sessões e logout" virou "Sessões e saída automática", com o botão "Salvar tempos de saída automática".
- Gestão de usuários: abrir um usuário comum e um Master com o mesmo número não traz mais a janela do outro.

### Tema escuro e cores

- Listas simples, listas com caixinha e árvores não ficam mais brancas no escuro (Automações e Requisitos da etapa, Condições E/OU, menções e "Quem recebe").
- Tema escuro: Tags do problema, Lembretes, Dispensar notificação, a justificativa da troca de classe de risco do fornecedor, a janela de motivo e o rodapé das Transmissões UDI com letras e caixas legíveis.
- Tema escuro: as caixas de data com caixinha (O.P., O.S. e Registro da O.P.) mostram a data inteira.
- A cor de aviso volta a aparecer: "Não" e "pendente" no Backup, a linha "Pendente" no Cadastro de modelo, o "Sim" do desvio na Leitura de armazenagem, "Manutenção vencida…" no Recurso e o aviso da Importação.
- "Visão geral — Financeiro e RH": os valores dos cartões ficam visíveis em todos os temas.

### Conta e avisos

- "Reenviar código" diz se o e-mail saiu ("Este e-mail já está confirmado…" ou "Criamos um novo código, mas não conseguimos enviá-lo por e-mail…").
- Fim do cadastro: "Sua conta está pronta. Seu usuário para entrar: …", e a tela de entrada já vem com o usuário preenchido.
- Central de notificações: aviso da manutenção do recurso que vence em até 30 dias, com o ícone 🔧.
