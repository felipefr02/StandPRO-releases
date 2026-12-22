## v2.2.25.130 (2026-12-21) — Ações ▾ no alto das telas, normas da empresa, do projeto, da produção e de Compras, Dashboards revistos, Foco no menu, nota fiscal na Entrada, compra em caixa e Enviar ao fornecedor

### Alto das telas e janelas

- Fichas com 3 ou mais ações no alto: as ações se recolhem no botão "Ações ▾", o primeiro da faixa; "Salvar", "×"/"✕", "–", "Carregando…" e "Tentar carregar novamente" continuam sempre à mostra, e com 1 ou 2 ações nada muda.
- Lista do "Ações ▾": as ações vêm em grupos ("Documentos e registros", "Criar a partir desta ficha", "Andamento e aprovação", "Ajustes desta tela" e "Outras ações"), cada uma com o desenho, o nome em negrito e uma frase curta (por exemplo "Vínculos" — "Registros ligados a esta ficha"); a ação desligada aparece apagada.
- Lista do "Ações ▾": escolher um item faz o mesmo que clicar no botão, com as mesmas regras; ela abre embaixo do botão (ou em cima, quando não cabe), funciona com as setas, Home/End, Enter e Esc e fecha com um clique fora; na O.P. e na O.S. concluídas ela continua ligada.
- Janelas de registro com 2 quadros ou mais: setinha antes do título de cada quadro ("▾" aberto, "▸" fechado); clicar na setinha ou no título recolhe o quadro e os de baixo sobem, e a escolha fica guardada por pessoa e por janela.
- Quadro recolhido abre sozinho quando o Salvar leva a um campo obrigatório que está nele ou quando o Tab entra nele.
- Registro novo salvo: a ficha gravada abre no mesmo lugar e na mesma janela (antes abria outra janela solta) no Modelo do produto, na Saída de máquina nova, no Inventário, na Transferência, no Pedido e na Solicitação de compra, na Reclamação, no Recurso, no Equipamento de medição, nos Usuários e na nova revisão do POP.
- Sugestões "Abaixo do mínimo" da Tela inicial e do aviso: a Solicitação de compra nova (ou o Pedido de compra, para quem só tem o Pedido) abre por cima, sem trocar a tela principal pela lista.
- Avisos da Validação de processo e do Histórico de Auditoria: o "Abrir" mostra a lista na tela principal, ao lado do menu (antes numa janela separada).
- O título das janelas mostra o "&" de nomes como o da empresa.

### Nome no lugar do "#número"

- Títulos das janelas de cadastro mostram o nome do registro no lugar do número interno e acompanham o campo enquanto se digita (por exemplo "Editar modelo — MOD-03 (Mini 4D)"): Cliente, Fornecedor, Documento do fornecedor, Modelo do produto, Modelo de campos, Modelo de documento, TAG customizada, Equipamento de medição, Estrutura do produto, POP, Processo produtivo e Software validável.
- Qualidade: o título mostra o nome ou o código no Programa de auditoria, no Recall, na Tecnovigilância, na Competência, no Treinamento (pessoa — competência), na Avaliação de fornecedor e na Validação de processo; a Auditoria interna passa a "Editar Auditoria Interna nº N".
- Projeto: DHF, DMR, RMF, Revisão de risco, Arquivo de usabilidade e Submissão por mercado mostram o modelo (e a versão) no título, e as janelas de Entradas, Saídas, Revisões, Transferência e Exportar do DHF não mostram mais o "#N".
- Estoque: "Lançamento do estoque nº 12" e "Editar transferência nº N", com o número que a lista mostra, e o Inventário cíclico com "nº" nas mensagens (por exemplo "Inventário nº 5 excluído.").
- O modelo do produto aparece como "código (modelo)", sem o "#3 —" na frente, nas listas de DHF, RMF e Revisões de risco e na escolha do modelo do DHF, DMR, RMF, Revisão de risco, Usabilidade e Dossiê.
- Janela de assinatura: o texto cita o modelo, a estrutura ou o processo pelo nome (por exemplo "… do modelo MOD-03 (Mini 4D)") no DHF, DMR, RMF, Revisão de risco, Usabilidade, Submissão, Dossiê e Validação de processo.
- Tecnovigilância mostra o nº de controle da reclamação de origem; a Aprovação condicional do fornecedor mostra "Aprovador atual: …" com o nome e cita o fornecedor pelo nome; o Arquivo de usabilidade mostra os riscos como "código — perigo".
- Listas: títulos de coluna por extenso, "Código de verificação" (antes "Hash") no RMF e nas Revisões de risco, "RMF atualizado?" (antes "RMF atual.?") e "Enviado em" (antes "Upload em") nos Documentos do fornecedor; as colunas que cada pessoa escolheu continuam como estavam.
- Janelas de lotes e de números de série: a coluna "Nome do depósito" ganhou o acento.

### Vínculos

- "🔗 Vínculos" também na Entrada de material, no Pedido de compra, na Solicitação de compra, na Transferência, no Lançamento do estoque, no Inventário, no Arquivo de usabilidade e no Software validável.
- Janela "Vínculos": o "Abrir" abre também o arquivo de usabilidade, o software validável e o laudo de ensaio.
- Saída de material: na janela dos números de série, a coluna "↗" em cada série escolhida abre o registro de onde ela veio (entrada, O.P., lançamento ou transferência); sem origem, avisa "Esta série não tem entrada de origem registrada.".
- Saída de material: o "↗" do lote acha a origem também do lote em quarentena ou com inspeção pendente.

### Norma da empresa

- Ajustes › Empresa › "Documentos da empresa" (a primeira página da Empresa): no alto, o CBPF e o responsável técnico em vigor e a faixa dos modelos de classe III ou IV, com "Todos dentro do CBPF válido." ou "Fora do CBPF válido: …".
- "Documentos da empresa": lista com "Tipo", "Número", "Validade", "Situação" e "Arquivo" e o botão "+ Novo documento"; a situação aparece como "✓ Em dia", em amarelo perto de vencer e em vermelho vencida, e para renovar ou corrigir cadastra-se outro, que deixa o anterior "Substituído".
- Janela "Novo documento da empresa": "Tipo do documento *" (CBPF, responsável técnico e outros documentos), os campos de cada tipo e o arquivo obrigatório (PDF, imagem, Word ou Excel de até 50 MB); o aviso no sino vem 180 dias antes de vencer no CBPF e 60 dias nos outros.
- Documento da empresa salvo: abre só para consulta, com "👁 Abrir" e "⬇ Baixar".
- Avisos de documento da empresa vencendo ou vencido e de modelo fora do CBPF: vão para o Master e para quem mexe nas Permissões, e o "Abrir" leva a Ajustes já em "Documentos da empresa".
- Qualidade › "Provas da RDC 665", logo abaixo de "Evidências" e com a mesma permissão: para cada parte da norma, onde está a prova no Stand PRO, quantos registros há no período e o último, por capítulo, com o resumo de quantas partes têm prova, pedem atenção ou estão sem nada cadastrado.
- "Provas da RDC 665": "📅 Período" com "Aplicar", "Abrir a tela" (ou dois cliques) para ir à tela da prova numa janela própria, "⬇ Exportar" e "🖨️ Imprimir".
- "Provas da RDC 665": o Master pode marcar uma parte como "Não se aplica…" com o motivo (a linha fica cinza, sai das contas e o motivo sai na folha impressa) e desfazer com "Voltar a valer".
- Gerar documento: TAGs do RT da empresa @ERN (nome), @ERC (conselho), @ERR (nº do registro) e @ERU (UF) em todo documento; as @RTN, @RTC, @RTR e @RTU continuam sendo do RT do cliente.

### Norma do projeto

- Modelo do produto: botão "🧪 Laudos e ensaios" no alto, depois do GSPR, abre os "📋 Planos de ensaio" e os "🧪 Laudos e certificados" do modelo, com "+ Novo plano", "+ Novo laudo", a situação em cor (verde em dia, amarelo vencendo, vermelho vencido), "Atualizar" e "Exportar planilha".
- Ficha do plano de ensaios: código, data, situação, "Unidade a ensaiar" (escolhida entre as unidades da produção do modelo), "Normas e edições *" e "Configuração", com "Documentos" e "Excluir" (pede o motivo).
- Ficha do laudo: ensaio, laboratório, "Nº do laudo *", datas com a validade ou "Este laudo não vence", a unidade ensaiada pelo número de série (ou "Protótipo (não é da produção)", com o motivo) e o arquivo do laudo em PDF de até 50 MB, com "👁 Abrir" e "⬇ Baixar"; no alto, "Documentos", "🔗 Vínculos" e "Excluir".
- Ficha do laudo: avisa quando a data do ensaio é anterior à do plano escolhido ("O plano deve ser escrito antes dos testes.").
- GSPR do modelo: nas linhas do tipo "Ensaio", o "⌕" da Referência abre "Selecionar laudo" e põe o número do laudo escolhido (digitar continua valendo).
- Dossiê regulatório: a linha dos ensaios mostra os laudos do modelo embaixo do resumo ("Laudos do modelo: …").
- Aviso de laudo vencendo ou vencido: vai para quem tem o Modelo do produto, e o "Abrir" abre o laudo.
- DHF: botões "✔ Verificações" e "🎯 Validação" no alto, depois de "Saídas".
- "✔ Verificações": uma linha por entrada de projeto, com método, critério de aceitação, resultado, data, quem verificou e o relatório (um laudo do modelo escolhido pelo ⌕ e aberto pelo ↗, ou o nome do relatório); a faixa do alto diz o que falta verificar.
- "✔ Verificações": o "Salvar" grava só as linhas mudadas, e "Aprovar verificação" aprova a linha com a assinatura eletrônica; a linha aprovada fica travada, com "Aprovada por … em …".
- "🎯 Validação": como foi validado, os números de série das unidades usadas, as necessidades do usuário cobertas (as que faltam em vermelho), o protocolo e o relatório (com "👁 Abrir" e "⬇ Baixar") e o resultado, com "✍ Aprovar validação" pela assinatura eletrônica e "Documentos".
- Entradas de projeto do DHF: tipo novo "Necessidade do usuário"; nos tipos sem cadastro próprio, a ⌕ da fonte escolhe uma reclamação do modelo ("Selecionar reclamação") e a ↗ abre a reclamação.

### Norma da produção

- Característica técnica: coluna "Quando medir" na grade, com "Na conclusão (inspeção final)" ou a etapa do Kanban da O.P.
- Kanban da O.P.: sair de uma etapa que mede características abre "O que falta para mover" com uma tabela por característica ("Máquina (nº de série)", "Valor medido" e "Resultado") e os botões "Salvar medições", "Salvar campos" ou "Salvar e mover".
- Medição "Não conforme": o cartão fica na etapa e o aviso diz o número da não conformidade aberta; depois do conserto, mede-se a máquina de novo.
- Conclusão da O.P.: quadro "Inspeções das etapas" com o que já foi medido e, com 2 ou mais máquinas, uma tabela por característica com o "Resultado conferido" de cada máquina.
- DHR da máquina: quadro "Inspeções e testes", só para ler, depois dos componentes (não aparece sem medições).
- Modelo do produto: "Origem do produto *" ("Fabricado pela empresa" ou "Comprado pronto, vendido com a nossa marca") e, no comprado, "Fabricante original *" escolhido nos Fornecedores, com "↗".
- DMR: o produto comprado pronto aparece como "… (comprado pronto)"; escolhido, o DMR mostra o fabricante original, o "Produto (item do estoque)" e "↗ Modelo do produto", sem pedir estrutura.
- DMR do comprado pronto: cartão "Quem responde por cada parte" com as 8 partes ("Nossa empresa", "Fabricante original" ou "Os dois", e o documento que comprova), e aprovar cobra todas.
- Ajustes › Empresa › Ordem de produção: caixa "Barrar a conclusão da O.P. e da O.S. com processo validado vencido" (só o Master); desligada, a ordem conclui e mostra o aviso do processo vencido.
- Processo produtivo: quadro "📍 Onde este processo é usado", com as etapas e as máquinas ligadas ("⌕ + Etapa", "⌕ + Máquina" e "↗").

### Ordens de produção e serviço e Kanban

- Etiqueta UDI da O.P. e do Modelo do produto: quadro LOT com o lote, a validade marcada sai com a ampulheta na linha da data, e a coluna da direita leva só as linhas que têm dado, cabendo nos 40 mm.
- Kanban da O.S., da O.P. e do Pedido de venda: "+" no cabeçalho de cada etapa abre o cadastro novo já naquela etapa ("A ordem vai ser criada nesta etapa."), só para quem pode usar o "Novo" da lista.
- O.S. e O.P.: mudar a etapa pela própria ordem com alteração por salvar salva antes ("As alterações da ordem são salvas antes.") e, faltando campo, abre "O que falta para mover", como no Kanban.
- Indicadores do Kanban: quadro "Parados agora" (Média, Maior, Cartões); dois cliques numa etapa mostram os cartões que formam o número, e dois cliques num cartão abrem a ordem.
- Indicadores do Kanban: "Passou" virou "Fora do prazo" (e "Atrasado há"), coluna "Mudou" em relação ao mês anterior (verde ou vermelho), etapa que saiu do quadro aparece "(excluída)", botão "Atualizar", e o mês e o filtro ficam lembrados.
- Automações da resposta do cliente à proposta: campo "Mover o cartão para a etapa" ("Não mover o cartão" para só avisar); a mesma automação avisa, move ou faz os dois, e o cartão só anda para frente.
- Automações: as do Pedido de venda não atrapalham mais o Salvar da O.S. e da O.P., e antes de salvar o programa aponta a automação sem nome, sem etapa ou sem quem recebe.
- O.S.: faixa amarela no alto quando o número de série está num recall aberto, com "📣 Abrir recall".
- Aviso da resposta do cliente à proposta (Central e Tela inicial): "Ver aprovação" (ou "Ver reprovação") abre o Resumo da proposta e "Abrir ordem", ao lado, abre a O.S.; o balão do aviso novo também abre o resumo, que mostra a O.S. e o cliente no título.

### Pedido de venda e clientes

- Lista de pedidos de venda: "📥 P04-LGCD (Excel)" abre a janela "Planilha P04-LGCD" (uma linha por equipamento vendido), com "De", "Até", "Período pela", "Cliente", "Etapa", "Com os concluídos" e "Gerar planilha".
- Requisitos da etapa do Kanban do Pedido de venda: "+ Exigir um documento", com "Tem anexo em Documentos" (escolhendo o tipo do anexo) ou "Tem documento gerado do modelo".
- Documentos do Pedido de venda: campo "Tipo" ("Alvará", "Comprovante RT", "Contrato assinado", "NF" ou "Regulamento do curso"), que aparece na lista antes da descrição.
- Pedido de venda: aviso em vermelho embaixo da validade do alvará e da validade do registro do responsável técnico quando vencem antes da data do pedido ("Venceu em …, antes da data do pedido."); só avisa, o Salvar continua igual.
- Cliente: "Inscrição estadual" e "Inscrição municipal" (com CNPJ) e "Nacionalidade" e "Profissão" (pessoa física, com lista e digitação livre); nenhum é obrigatório.
- Novos campos: opções "Cliente: nacionalidade (pessoa física)", "Cliente: profissão (pessoa física)", "Cliente: inscrição estadual" e "Cliente: inscrição municipal" no "Se vazio", e a TAG customizada com #NACIONALIDADE e #PROFISSAO.

### Estoque

- Item do estoque: botões "Entrada de material", "Saída de material" e "Inventário" no alto abrem o registro novo por cima, já com o item (o Inventário no depósito padrão, na linha dele); ao fechar, os saldos são lidos de novo.
- Item do estoque: botão "Extrato", ao lado do "Histórico de preços", com cada entrada e saída da mais nova para a mais antiga ("Data", "Movimento", "Detalhe", "Depósito", "Entrou", "Saiu" e "Saldo"), o "Saldo de hoje: …" e o "Abrir" do movimento.
- Item novo: a grade de depósitos vira "Quantidade atual"; ao salvar, a quantidade entra como Entrada de material "Saldo inicial" ("✓ Item criado, com a quantidade atual no estoque"), e o item por lote ou por série fica em 0.
- Item do estoque, "Dados de compra": campo "Quantidade por unidade de compra" ("1 CX = [12] UN"), aceso só quando a unidade de compra é diferente da do estoque; vazio fica "sem conversão".
- Item de impacto "Alto" com um fornecedor só ou sem fornecedor: faixa amarela no quadro "Fornecedores deste item", com "↗ Documentos do fornecedor"; ela some com outro fornecedor ou com um "Plano de contingência" dentro da validade.
- Lista de itens do estoque: colunas "Grau de impacto" e "Fornecedores" (com "⚠" no item de impacto Alto com 0 ou 1 fornecedor) e, com 2 ou mais depósitos ativos, o saldo de cada depósito logo depois da "Quantidade".
- Lista e janela de escolha de itens do estoque: a busca acha também pelo código de barras.
- Entrada de material, Saída de material e Inventário: campo "Ler código"; bipar o código de barras (ou digitar o código do item) e teclar Enter põe o item numa linha com 1 ou soma 1, e o rodapé diz o que aconteceu ("✓" ou "⚠").
- "Ler código": no Inventário a primeira leitura conta 1 e marca "Contado" (item por lote ou série continua pelo botão da linha); na Saída, avisa quando passa do que o depósito tem.
- Inventário novo: a "Qtd. contada" já vem com a quantidade do sistema, em cinza, e "Contado?" desmarcado; só as linhas marcadas contam.
- Entrada e Saída de material: o item escolhido já entra com quantidade 1 (a quantidade já digitada não muda).
- Importar itens do estoque: a coluna "Quantidade atual" entra como Entrada "Saldo inicial" no depósito padrão de cada item (item que já teve entrada ou inventário fica como está), e as colunas passam a "Estoque mínimo", "Estoque máximo" e a nova "Quantidade por unidade de compra".
- Importar itens: "⬇ Baixar planilha modelo" ao lado do "Selecionar..." (abas "Itens", "Exemplo" e "Como preencher"), e no fim a janela "Saldo inicial" mostra o que entrou e o que ficou, com "Abrir a entrada".
- Plano Grátis: a primeira planilha de itens entra sem convite, e as linhas com erro podem ser corrigidas e importadas de novo em até 24 horas.
- Primeiros passos: "Ver com dados de exemplo" cria itens, um fornecedor, entradas e saídas de exemplo e abre os Itens do estoque.
- Dados de exemplo: faixa "Você está vendo dados de exemplo." com "Apagar os dados de exemplo" no alto da Tela inicial e das listas de Itens do estoque, Entradas, Saídas e Fornecedores; o que foi usado em registros da pessoa fica.
- Estrutura do produto: saiu o aviso "Linha sem custo" (continua o de unidade diferente do cadastro).

### Entrada e saída de material

- Entrada nova sem pedido e sem O.P.: botão "📄 Ler nota (XML)" preenche o fornecedor (pelo CNPJ ou CPF), o número da nota e os itens, com a quantidade e o valor da nota.
- "Ler nota": o item de cada linha vem do que já foi escolhido antes para esse fornecedor, do código de barras ou do código; a linha sem item fica em laranja para escolher com dois cliques, e a escolha fica guardada para as próximas notas do fornecedor.
- "Ler nota": antes de trocar os itens, pergunta se já existe entrada com a mesma nota ou se os itens da tela serão trocados ("Ler a nota" ou "Cancelar"); arquivo que não é nota, de cancelamento ou carta de correção, com mais de uma nota ou acima de 5 MB tem aviso claro.
- "Ler nota" com fornecedor sem cadastro: "Cadastrar" abre o Fornecedor já preenchido com os dados da nota, e ao salvar ele fica escolhido na entrada.
- Entrada com item que tem conversão: colunas "Comprar em" (UN ou "CX (12 UN)"), "Qtd. na compra" e "Valor na compra"; em CX, a "Qtd. entrada" e o "Valor unitário" são calculados na unidade do estoque (10 CX a R$ 60,00 = 120 a R$ 5,00), com a dica "Valor arredondado" quando a conta não fecha.
- "Ler nota" com a nota na unidade de compra do item: a linha entra em CX já convertida ("Convertido de CX para UN na linha 2 (1 CX = 12 UN).").
- Pendências da Saída: "Mostrar as não atendidas", "☑ Selecionar" e "⊘ Não atender"; as marcadas, com o motivo (de 5 a 500 letras), saem da lista como "Não atendida", e a O.S. ou a O.P. pode ser fechada sem esses itens.
- Pendências da Saída: com "Mostrar as não atendidas", aparecem o motivo e quem marcou, com "Reabrir" na linha (ou "Não atendida — ordem fechada"); o motivo recusado volta com o texto já digitado.

### Compras

- Pedido de compra: "📨 Enviar ao fornecedor" manda o pedido em PDF pronto por e-mail (anexado; a resposta chega no e-mail de quem enviou, que recebe uma cópia) ou pelo WhatsApp (link que abre o PDF por 30 dias, com "Copiar mensagem"), e mostra os "Já enviados".
- Dados da conta Master: "Logo da empresa" ("Escolher logo…" e "Tirar logo"), que sai no alto do pedido de compra em PDF.
- Ajustes › Empresa › "Compras": caixa "Comprar só de fornecedor aprovado" (só o Master); desmarcada, o pedido não pede avaliação nem aprovação condicional e só o fornecedor bloqueado ou inativo fica de fora; marcada, o aviso diz onde o Master desliga.
- Ajustes › Empresa › "Compras": caixa "Aprovar o pedido de compra com assinatura antes de enviar, imprimir ou dar entrada".
- Pedido de compra com aprovação: o título mostra "⏳ Aguardando aprovação" ou "✔ Aprovado por … em …", e "✔ Aprovar pedido", antes do "📥 Dar entrada", pede a assinatura; enquanto não aprovado, enviar ao fornecedor, imprimir e dar entrada param com o aviso.
- Pedido aprovado alterado no fornecedor, nos itens, nas quantidades, nas unidades, nos preços, no desconto ou na moeda: o Salvar pergunta, com "Salvar e voltar para aprovação"; a janela de assinatura mostra "O que será aprovado:" com o fornecedor, a moeda, o desconto, o total e as linhas.
- Lista de pedidos de compra: coluna "Aprovação" ("✔ Aprovado" ou "⏳ Aguardando").
- Pedido de compra com entrada de material: agora só a linha do item que já chegou fica travada (não troca de item, não muda a quantidade, não sai e não muda de lugar); as outras linhas mudam, dá para incluir item, e o fornecedor continua travado.
- Inspeção de recebimento com três classes de defeito: colunas "NQA dos graves", "NQA dos toleráveis", "Defeitos críticos", "Defeitos graves" e "Defeitos toleráveis"; nenhum crítico é aceito, o resultado sai da pior classe e a decisão pede as três contagens.
- Inspeção de recebimento: os planos das três classes e o resultado do item escolhido aparecem embaixo da lista, a NC aberta cita os críticos e os toleráveis, e a inspeção feita antes aparece como foi.
- "Plano de amostragem padrão do item": "NQA dos graves", "NQA dos toleráveis" e a linha "Lotes seguidos em severa".
- 10º lote seguido em inspeção severa com o mesmo fornecedor: faixa vermelha "⛔ Inspeção suspensa" e novas entradas do item com esse fornecedor ficam paradas; "Retomar a inspeção" pede o motivo e a assinatura, e a contagem recomeça do zero, em severa.
- Aviso "Reavaliar fornecedor" da inspeção reprovada: só para quem tem Inspeção de recebimento, Avaliação de fornecedor ou Fornecedor (e o Master), não mais para a empresa inteira.
- Aviso "Abaixo do mínimo": vai para quem vê o Pedido de compra; sem a Solicitação, o "Abrir" abre um Pedido de compra novo com as sugestões "Abaixo do mínimo".

### Documentos

- POP, Modelo de documento, Especificação técnica e Política da Qualidade: caixa "🔒 Confidencial" na Identificação (grava na hora, sem acender o "Salvar"), com o selo vermelho "🔒 Confidencial" ao lado do título.
- Listas do POP e dos Modelos de documento: "🔒 " na frente do documento confidencial, e o "⬇ Baixar" do POP e do Modelo marcados sugere o nome "CONFIDENCIAL - …".
- Janela "Documentos" de qualquer registro: "🔓" ("Marcar como confidencial") marca o documento e "🔒" ("Tirar a marca de confidencial") tira; o marcado mostra o selo "🔒 Confidencial".
- Gerar documento: caixa "🔒 Gerar como confidencial" antes da escolha do modelo; a TAG {CONFIDENCIAL} sai "CONFIDENCIAL", o Word novo já sai marcado, e os modelos marcados aparecem com "🔒 ".
- "⬇ Baixar" logo depois do "👁 Abrir" no Modelo de documento, no POP (Word e PDF), na Entrada e na Saída de material, no Documento do fornecedor, na Avaliação de fornecedor, no Treinamento, na Avaliação de calibração e no Relatório PMS: salva uma cópia onde a pessoa escolher (começa na pasta Downloads), sem abrir, e avisa "✓ Arquivo salvo.".
- Qualidade › "Lista mestra de documentos", abaixo do POP e com a mesma permissão: POP, Política da Qualidade, Modelos de documento e Especificações técnicas numa lista só de consulta, com "Revisão", "Situação", "Confidencial", "Aprovado em", "Aprovado por", "Próxima revisão" e "Distribuição", o filtro do tipo e "Mostrar também rascunhos e obsoletos"; o "⬇ Exportar" oferece a planilha pronta "Lista mestra".
- POP aprovado: a frase do rodapé conta a distribuição criada para a revisão nova.
- Distribuição de documentos: coluna "Situação" na lista e faixa amarela na distribuição criada pela aprovação do POP, dizendo o que entregar e o que recolher.
- Distribuição de documentos: a linha ainda sem data da entrega grava; marcar a ciência, o treinamento ou o recolhimento pede a data.
- Documento de nome comprido abre normalmente (antes dava "Arquivo não encontrado.").

### Qualidade

- Análise crítica: grade "Ações decididas" no lugar do texto, com "O que foi decidido", "Responsável" (pessoas da conta), "Prazo", "Situação" e "CAPA ligada" (⌕, × e ↗); o título avisa quantas ações da análise anterior seguem abertas.
- Análise crítica concluída: a Situação e a CAPA de cada ação ainda mudam, gravam na hora e ficam no Histórico.
- Competência: bloco "📝 Novos campos" depois da descrição (função, escolaridade e experiência mínimas), levado também pelo "📋 Copiar dados".
- Auditoria interna: "📣 Comunicar achados" envia os achados ao responsável da área auditada, no sino e no celular; depois vira "📣 Comunicar de novo", e a auditoria mostra se foi comunicado ou se a área já está ciente.
- Janela "📣 Achados para a sua área", aberta pelo "Ver achados" do aviso: os achados com "✔ Estou ciente", que grava o nome, o dia e a hora.
- CAPA nova: já vem com os prazos da análise da causa, da execução e da verificação da eficácia pela data da ação, e ao lado de cada prazo aparece "Faltam N dia(s).", "Vence hoje." ou "Venceu há N dia(s)…".
- CAPA: atividade vencida e sem conclusão fica com o prazo em vermelho ("Venceu em …"), o título da grade conta as vencidas, e o "Responsável" sugere as pessoas do sistema.
- Ajustes › Empresa › "Ação corretiva (CAPA)": os dias de cada fase e quantos dias antes avisar de uma atividade (começam em 30, 90, 180 e 7), só o Master altera.
- Não conformidade com "Concessão" ou "Usar como está": pede a avaliação de risco da concessão e a Gravidade; a Gravidade Alta pede confirmação, e concessões do mesmo item nos últimos 12 meses geram aviso.
- Reclamação: faixa vermelha "🚨 Óbito informado" ou "🚨 Lesão grave informada", com o prazo da ANVISA, quantas pessoas foram avisadas e "🛡️ Gerar Tecnovigilância".
- Reclamação: faixa amarela quando a série ou o lote está num recall aberto, com "📣 Abrir recall" (para quem pode abrir recall), e a coluna "Recall" na lista.
- Reclamação: a Gravidade passa a ser pedida para ir a "Em investigação" ou concluir direto de "Recebida", antes da assinatura.
- Avisos de óbito ou lesão grave e do prazo da ANVISA ou da FDA na tecnovigilância: vão para quem tem a Tecnovigilância, e o "Abrir" leva à reclamação ou à notificação.
- Recall: situação "Não necessário", só a partir de "Aberto", com motivo e assinatura e sem exigir unidades; ele fica só para consulta e volta escolhendo "Aberto" (com motivo e assinatura).
- Recall: o prazo de notificação é calculado pela data da decisão e pelo caso da RDC 551 (3, 10 ou 30 dias), com o aviso "Notificar a ANVISA até …" (quantos dias faltam, vence hoje ou atrasado).
- Recall: "📨 Aviso aos clientes" abre a lista dos clientes (unidades, aviso enviado, recebimento e documentos), com "📄 Gerar carta", "✉ Registrar aviso" e "📎 Documentos"; registrar o aviso passa as unidades do cliente para "Notificada".
- Recall, janela "Registrar aviso": "Enviado em *", "Meio *", recebimento confirmado, comprovante (escolhido entre os documentos do recall) e observação.
- Histórico de Auditoria: a situação aparece por extenso em "Antes" e "Depois", também nas linhas que juntam vários campos, e o valor gravado fica na dica do mouse.
- Política de retenção: fechar com alteração por salvar pergunta como as outras telas, e o "Salvar" só acende quando algo mudou.

### Mudança e risco

- Ajustes › Empresa › "Mudança e risco": quatro caixas, desligadas no começo e só para o Master, para exigir na Mudança (ECN) as avaliações e o responsável e prazo de cada impacto, a nova versão aprovada do DHF e do DMR e a verificação preenchida, e no RMF as medidas de controle verificadas e eficazes.
- Mudança (ECN), impacto: "Responsável" e "Prazo", a caixa "Não precisa de nova versão (escreva o motivo na descrição)" no DHF e no DMR, e a área nova "Histórico de projeto (DHF)".
- Mudança (ECN), grade de impactos: colunas "Responsável" e "Prazo" ("Falta" e "· vencido" em vermelho), o resumo no título e, nas linhas do DHF e do DMR, a nova versão aprovada (com "↗") ou "Falta a nova versão aprovada".
- Mudança (ECN) com as travas ligadas: "Sugerir impactos" já traz as linhas que faltam, e aprovar ou implementar sem cumprir mostra o que falta em "Resolva antes:".
- RMF: coluna "Verificação da medida" na grade "Riscos deste RMF" e, com a trava ligada, o aviso das medidas ainda não verificadas como eficazes.

### Validações e equipamentos

- Equipamento de medição: "🔧 Manutenções" com o histórico, "+ Registrar manutenção" e "Abrir"; o registro cancelado fica riscado com o motivo, e "Última manutenção" e "Nº" da ficha passam a vir do histórico.
- Janela "Registrar manutenção": data, "Preventiva" ou "Corretiva", o que foi feito, quem fez, o nº do relatório e os arquivos ("📎 Documentos"); "Cancelar registro" pede o motivo.
- Validação de processo: "📎 Documentos" depois de "Alterar regras dos campos" (também no estudo aprovado), que gera o Word do estudo com os critérios IQ/OQ/PQ e o "Conforme" em "Sim", "Não" ou "N/A".
- Validação de software: o "Pacote VMP/VSR" passa a incluir IQ/OQ/PQ, igual ao do site, e as evidências do SGQ aceitam IQ, OQ e PQ.
- Kit de validação do Stand PRO: faixa "Versão em uso · Versão validada" e, para o Master, "Criar o estudo no sistema" (depois "Abrir o estudo"), que cria o estudo em rascunho na Validação de software com os casos do Kit.

### Dashboards

- Janela Dashboards: os painéis ficam sempre à vista em "Painéis", por área (Estoque, Técnico, Compras, Qualidade e Vendas); sem painel aberto, "Escolha um painel" mostra um botão para cada um, e os nomes perderam o "Dashboard" da frente (por exemplo "Ordens de produção" e "Itens do estoque").
- Botão Dashboard do menu: com a janela já aberta, atrás de outras ou minimizada, traz a janela para a frente.
- Barra do período igual em todos os painéis: "Este mês", "Mês passado", "Últimos 12 meses", "Este ano", "Tudo" e "Escolher…"; o período e o último painel ficam lembrados por pessoa, e só aparece o filtro que muda o painel aberto.
- O.P. e O.S.: a caixa "Modelo" filtra de verdade os números, as barras e as listas (antes a caixa "Produto" não filtrava).
- O período aparece escrito no alto e embaixo dos números; número que não deu para ler mostra "—" com o aviso "⚠ Atualização parcial…", e o gráfico vazio diz o motivo.
- Faixa "Precisa de atenção · Situação de hoje" no alto dos painéis (ordens abertas e atrasadas, pedidos atrasados, entrega atrasada, CAPAs atrasadas e com eficácia vencida, reavaliação de fornecedor vencida), com o 0 em verde.
- Clicar num número, numa barra ou num mês abre a lista só com os registros que o formam ("clique para ver a lista"); na Reclamação, "Ver lista →" nos cartões em evidência.
- Comparação com o período anterior ao lado dos números (por exemplo "▲ 12%" em relação ao mês anterior), com os dois períodos na dica do mouse.
- Gráficos: nomes deitados com "…", meses com o ano (por exemplo "Mar/25"), barras do mesmo nome juntas, títulos sem "Top 10" e, nos Equipamentos de medição, a legenda "Atrasado", "Perto do prazo" e "Em dia".
- Pedidos de venda, Pedidos de compra, Entradas e Saídas: "Ver em" troca os gráficos entre quantidade e valor (R$), com a média por pedido, entrada ou saída e os gráficos novos "Clientes com mais pedidos", "Fornecedores com mais pedidos" e "Itens em mais saídas".
- Entradas de material: linha "Inspeção: … aprovadas, … reprovadas, … pendentes" quando houve inspeção no período.
- Clientes: "Clientes com movimento" (com pedido ou O.S.) e os gráficos "Clientes com mais movimento" e "Clientes com movimento por mês".
- Itens do estoque: "Valor do estoque" pelo custo médio, "Itens parados" (sem movimento há 90 dias), "Maior valor em estoque (R$)", "Mais usados nos últimos 90 dias" e a tabela "Itens parados há mais de 90 dias".
- Armazenagem: colunas "Temperatura" e "Umidade" com a faixa do local, a medida fora da faixa em vermelho ("Fora da faixa") e a coluna "Monitoramento".
- "Exportar" (planilha com o resumo e uma aba por quadro) e "Imprimir" (janela "Imprimir o painel", com a prévia da folha) no alto de cada painel.
- Ajustes › Empresa › "Metas" (só o Master): "Total de vendas por mês" e "Pedidos de venda por mês"; no painel de Pedidos de venda, os números ganham a barra da meta e "Meta do mês: …".

### Tela inicial, Foco e menu

- Botão "Foco: Tudo ▾" no alto: escolher "Tudo" ou as áreas ("Estoque", "Compras", "Ordens de serviço", "Produção", "Vendas" e "Qualidade") muda o menu na hora, vale também no site e em outro computador e não muda o que cada pessoa pode fazer.
- Pesquisa do menu: acha também o que está fora do foco ("— fora do seu foco"), com "↳ Incluir no foco".
- Primeira entrada do Master numa conta nova pergunta "Qual o seu foco?", e Ajustes › Empresa › "Foco padrão" (só o Master) define o menu de quem ainda não escolheu.
- Tela inicial: o Mapa, os Primeiros passos e os atalhos padrão seguem o foco.
- "Gerar planilhas" saiu do menu da Qualidade e do Mapa da Tela inicial; as planilhas prontas ficam no "⬇ Exportar" de cada lista.
- Tela inicial: "CAPAs em aberto +30 dias" e "NCs fechadas no último mês" abrem só os registros do número (antes a lista inteira).
- Tela inicial: "Aguardando decisão assinada" abre uma janelinha com "CAPAs", "Mudanças (ECN)" e "Inspeções de recebimento" e a quantidade de cada um (antes só as CAPAs).
- Tela inicial: o número que não deu para ler fica com "—" e "indisponível" (antes o cartão sumia), e o "Atualizar", sempre ligado, relê a tela inteira.
- Tela inicial: "🕘 Recentes" voltou a mostrar as últimas telas abertas no computador, com "há N dias".

### Listas

- Toda lista: "⬇ Exportar" depois de "Colunas" abre "Exportar planilha", para marcar as colunas e escolher "Os que estão na tela" ou "Todos os registros da lista".
- Exportar: a escolha das colunas fica guardada por pessoa e por lista, sem mexer em "Colunas", com "▲ Subir", "▼ Descer" e "Voltar às colunas da lista".
- Exportar: nas listas que têm planilha pronta, "O que exportar" oferece a lista ou a "Planilha pronta: …".
- Gestão de usuários: não pede mais o plano Profissional (quem assina o Estoque também abre).

### Plano, conta e avisos

- Plano Grátis: o aviso de plano virou convite, com o que se ganha, o preço, "Fazer upgrade" e "Agora não", no 2º depósito, ao importar planilha, no limite de 20 entradas (e dos outros cadastros) e no novo usuário.
- Nova O.S. ou O.P. para quem ainda tem os 7 dias grátis: "Use as ordens por 7 dias grátis", com "Começar os 7 dias".
- Plano Grátis: faixa embaixo da lista a partir de 80% do limite, com "Agora não" e "Conhecer o plano".
- Alto da Tela inicial: os dias que faltam do teste do Profissional, o fim do teste e "Seu estoque já tem N itens com saldo", com "Escolher o plano"; a Assinatura abre por cima da tela.
- Plano Estoque: o limite vale só para os documentos e diz "Cota do Plano …" e o plano que libera.
- Plano de fundo: "Ajustar a parte da imagem", com as abas "Computador" e "Celular" (arrastar, aproximar e "Voltar ao centro").
- Sistema ocupado: o programa tenta de novo sozinho por alguns segundos antes de mostrar "O Stand PRO está ocupado agora. Tente de novo em instantes.".
