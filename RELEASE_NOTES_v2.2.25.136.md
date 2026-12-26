## v2.2.25.136 (2026-12-26) — Últimos acertos da ordem de produção, da ordem de serviço e do Kanban

### Concluir a ordem e assinar

- O.P. e O.S. salvas: o botão "Concluir ordem" fica no alto da janela. Na O.P. concluída, aparece "Liberar produto", só para quem pode liberar.
- A ação se chama "Concluir" e a ordem fica "concluída" em todas as telas. "Liberar" ficou só para o produto. Antes, cada tela usava um nome: encerrar, fechar ou registrar.
- Tela de concluir: o botão de baixo diz "Concluir ordem" quando a conclusão está marcada. Ao fechar com a conclusão marcada, a pergunta também diz "Concluir ordem". Antes, dizia "Salvar", e a ordem era concluída sem a pessoa perceber.
- O que falta preencher aparece numa lista só, antes da senha, e o cursor vai para o primeiro campo vazio. Se a ordem ainda não pode ser concluída, a janela da senha não abre.
- Resultado ou característica "Não conforme": o programa pergunta antes de pedir a senha. A característica sem valor medido começa como não conforme.
- O que se assina mostra o número da ordem, e a mensagem do fim também: "Ordem de serviço 12/26 concluída."
- Antes de assinar, a tela avisa que a ordem vai ficar fechada. Depois de concluída, ela trava na hora.
- Senha errada: a janela diz quantas tentativas restam ou quantos minutos esperar, e continua aberta. Antes, fechava na terceira vez.
- Data de conclusão antes da data da ordem é recusada. A ordem antiga gravada assim continua podendo ser salva.
- A data de conclusão que a tela sugere só é gravada quando a ordem é concluída de verdade. Antes, ficava gravada também ao salvar sem concluir ou ao desistir na senha.
- O.P. salva, também a concluída: botão "Assinaturas" no alto e "Copiar dados" embaixo.

### Ordem de produção e ordem de serviço

- O Enter e o Esc não apagam mais nada nem jogam trabalho fora: nas perguntas de excluir e descartar, o cursor começa no botão que não perde nada.
- O.P. salva: produto e quantidade ficam travados, com o motivo escrito embaixo.
- Lista de peças: mesmo nome na O.P. e na O.S. A linha de texto pode ser escrita na própria lista. O tempo aceita 01:30.
- O.S.: botão "Atualizar valores" na lista de peças, no mesmo lugar da O.P. No fim, o rodapé diz quantas linhas mudaram.
- O.S. sem peças: só pergunta quando a ordem tinha peças e vai ficar sem nenhuma.
- Observações com várias linhas. O técnico vê as observações da ordem na tela de concluir, só para ler.
- Técnico responsável: o campo sugere os nomes das pessoas ativas. Quem quiser escreve outro nome.
- Número de série que não existe ou é de outro produto: aparece um aviso embaixo do campo. É só aviso.
- As listas de Proprietário e Produto da O.S. são lidas de novo ao abrir, e o cadastro que acabou de ser feito aparece.
- Cópia da O.S.: não leva mais o problema encontrado, a solução nem a peça aprovada.
- A caixa "Habilitar edição do técnico" saiu da O.S.

### Novos campos e modelos de campos

- Número, CPF, CNPJ, telefone, e-mail e hora são conferidos ao salvar, só no campo que foi mudado. A frase diz o campo e o que corrigir.
- Campo obrigatório vazio ou com erro: a tela abre a parte onde ele está, mesmo escondida pela etapa, e põe o cursor nele.
- Salvar recusado: o que foi digitado continua na tela. Depois de salvar, o cursor fica onde estava.
- Todos podem ver as outras seções da ordem. Quem não cuida dos modelos só lê.
- Seção aberta por pendência da etapa continua aberta depois do Salvar.
- Trocar ou tirar o modelo pergunta quando há algo digitado. Ao trocar o produto de uma ordem nova, o modelo acompanha.
- Modelos de campos: a lista mostra os produtos vinculados e tem o botão "TAGs customizadas". Ao tirar um campo ou excluir um modelo, a tela diz onde ele é usado. "Limpar as seções" pergunta antes.
- TAG criada de dentro do modelo entra no fim dos campos, e vale para todos os formulários.

### Kanban, etapas e listas

- Depois de mover um cartão, o aviso traz "Desfazer" por 10 segundos.
- "Mover para", no botão direito, pergunta antes. Quando a mudança é recusada, o aviso diz em que etapa o cartão continua e por quê.
- "Separar um cartão por máquina", com pergunta, como no site.
- As listas de O.P. e O.S. abrem no Kanban ou na Lista, como a pessoa deixou. Os botões são "Editar etapas" e "Mostrar encerradas".
- A busca acha palavras soltas, sem acento e em colunas diferentes. No quadro, mostra também a etapa oculta quando o cartão está nela.
- Lista estreita: a busca e a caixa de status continuam aparecendo. Antes, a busca sumia.
- A ordem encerrada aparece como "Concluída" ou "Cancelada" na lista. A coluna "Número/ano" ordena pelo ano e depois pelo número.
- Cancelar ou excluir: a pergunta diz qual ordem. Se der erro, aparece só o motivo.
- Etapas: "Em uso" no lugar de "Ativa". Tirar de uso uma etapa com cartões pergunta e diz quantos vão para "Sem etapa".
- Requisitos: os títulos dizem "para entrar" ou "para sair". "+ Exigir um campo específico" só mostra campos que existem naquele tipo de ordem. Dá para exigir uma seção só em alguns casos.
- Automações: a nova começa ligada e pode ser retirada antes de salvar. Se uma delas falhar, a tela mostra o motivo.
- Etapas, automações e requisitos: se outra pessoa salvou antes, a tela pergunta se quer recarregar.
- Quadro no limite de cartões: avisa que há mais e que arquivar resolve.

### Fotos da ordem

- Foto que não sobe: o programa tenta três vezes. Depois de três seguidas, para e diz o motivo num aviso só, com o botão "Enviar as fotos que faltam".
- Concluir com fotos ainda subindo: o programa avisa e deixa escolher. Se a ordem for concluída, a janela fica aberta só para consulta e se atualiza sozinha quando o envio termina.
- Foto colada (Ctrl+V): o grupo que vai receber fica destacado. Se não der para saber, pergunta "Entrada ou Saída?".
- Pasta arrastada: entram só as fotos que estão direto nela, e a tela avisa o que ficou de fora.
- "Excluir" só aparece depois de "Selecionar". Fechar no meio de "Baixar todas" ou de "Excluir" pergunta.
- Ordem encerrada: antes de enviar, avisa que depois não dá para excluir.

### Documentos, modelos e comentários

- O.P. com mais de uma máquina: ao gerar o documento, dá para escolher todas as máquinas ou uma só. O nome do arquivo leva o número de série.
- Documento gerado: todas as tabelas de itens são preenchidas, e o texto de várias linhas sai em várias linhas. O nome do Word leva o nome do modelo, como no site.
- Enquanto envia, a tela diz "Enviando 2 de 5". Se não subir, diz o motivo de verdade.
- "Abrir modelo" abre uma cópia só para olhar. Se o modelo foi mudado no computador, dá para atualizar, desfazer ou voltar.
- Modelo de documento: a tela diz qual TAG não existe em qual formulário. Sem conexão, diz que não conseguiu conferir.
- Comentários: o Enter não descarta o que foi escrito, e fechar com anexo por enviar diz quantos faltam. Com a ordem minimizada, "Acompanhamento e comentários" traz a janela de volta.
- Excluir vários registros: o cursor começa em "Cancelar", e a tela mostra que está conferindo.

### Qualidade

- A situação da não conformidade, da mudança e do risco aparece pelo nome. Atividades e prazos, checklist de segurança e validação de software mostram o número ou o nome. Antes, aparecia o número interno.
- O botão da auditoria diz "Nova auditoria interna", que é o que ele faz.
