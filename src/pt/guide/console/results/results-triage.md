---
title: "E-mails relatados"
tags:
  - E-mails relatados
  - Triagem
  - SOC
---

# E-mails relatados

> A fila dos e-mails que as pessoas relataram pelo botão do Outlook e do Gmail, um caso por mensagem.

## O que esta página faz

**E-mails relatados** é a fila do que as pessoas relataram pelo botão da PhishX no Outlook e no Gmail. Os relatos da mesma mensagem formam um **caso**. Nada é respondido sozinho, e nada de um e-mail relatado é carregado, executado ou seguido pela página.

## Vídeo: ação principal passo a passo

::: tip Passo a passo em vídeo: ler um e-mail relatado com segurança
O vídeo passo a passo final desta tela será publicado na Fase 7 (até 15/01/2027).
:::

## Tarefa principal: ler um e-mail relatado com segurança

1. Abra **Fila**: os casos que aguardam, quem está há mais tempo primeiro.
2. Abra um caso pelo assunto.
3. Leia **Verificação de links**: uma pista sobre os links da mensagem, com o nível de cada host e domínio.
4. Leia **Mensagem**: só o texto. Os destinos estão escritos de um jeito que não pode ser clicado (`hxxp`, `[.]`).
5. Abra **Aparência original** só se precisar do layout: o servidor escreve a mensagem de novo, sem scripts, formulários ou links ativos.

## Tarefas secundárias

### Visões

**Fila** tem os casos novos e os em análise. **Maliciosos**, **Spam**, **Seguros** e **Arquivados** têm os fechados, **Todos** todos os casos. **Simulações** lista as simulações da PhishX que as pessoas relataram: contam na campanha e nunca entram na fila.

### Filtros

Filtre por assunto, nível da verificação de links e período. **Mais filtros** traz o remetente, quem relatou, o domínio de quem relatou, anexos e "PhishX pelos cabeçalhos".

### Assumir, decidir e reabrir

Quem pode alterar (perfis de administração) tem, no caso:

- **Assumir**: o caso fica em análise com você. Outra pessoa pode assumi-lo depois, e o histórico guarda quem estava com ele. Também está no menu de cada linha da fila.
- **Veredito** e **Fechar o caso**: escolha **Malicioso**, **Spam** ou **Seguro**, escreva um comentário para a equipe se quiser. Ative ou desative **Avisar quem relatou** (e, se o veredito mudar depois de um envio anterior, **Enviar uma correção**). Use **Ver a resposta** para conferir o texto antes de fechar: cada pessoa habilitada da empresa recebe a resposta no seu idioma, sem links nem trechos do e-mail relatado, com `Responder para` no e-mail de relatos da empresa e o parágrafo opcional configurado pela empresa.
- **Manter «veredito»**: quando um caso fechado é relatado de novo, ele volta para a fila e o veredito anterior não é aplicado sozinho. Confira se é a mesma mensagem; a página pergunta antes de manter e permite avisar apenas quem relatou depois.
- **Reabrir**: um caso fechado ou arquivado volta a ficar em análise com você.

Se outra pessoa alterar o caso enquanto você olha, a sua ação não é aplicada: a página diz quem alterou e mostra o caso como está. Tudo fica no **Histórico**, com quem e quando.

### Criar rascunho de modelo de simulação a partir do caso

Perfis com permissão de escrita podem clicar em **Criar modelo de simulação** dentro do caso para abrir [Modelos › Empresa](/pt/guide/console/templates/templates-editor-and-ai) com um rascunho HTML higienizado: todos os links são substituídos por `%link%`, o objetivo vem como **Simulação**, nada é salvo antes da sua revisão e o recurso funciona mesmo com a IA da empresa desativada.

### Relatos com corpos diferentes

Quando os relatos de um caso não têm o mesmo corpo, a página avisa: leia cada corpo antes de decidir.

### Números da fila, Dashboard de Triagem e API SIEM

No topo da fila, quatro números mostram quantos casos aguardam, há quanto tempo está o mais antigo e as medianas de primeiro olhar e veredito no período filtrado. Abra **Ver os números** ou o [Dashboard de Triagem](/pt/guide/console/results/results-dashboards-triage) para analisar 12 meses de histórico, tempo p90 de veredito, top 20 relatores e exportar totais agregados em `.xlsx` sem PII. Para SIEM, `GET /api/v1/company/events/reports` inclui o resumo de triagem de cada relato.

### Ações em massa, parecidos, mesclar e separar

- **Ações em massa**: selecione até 100 casos na fila para **Assumir**, **Marcar como**, **Manter o veredito** ou **Mesclar**. Cada ação pergunta antes e ignora casos alterados por outra pessoa; casos relatados de novo ou com corpos diferentes não são decididos em massa.
- **Parecidos e mesclar**: no caso, **Parecidos** lista outros casos abertos com o mesmo remetente e assunto ou o mesmo host crítico. Mesclar reúne os relatos no caso mais antigo e pode ser desfeito tirando um relato.
- **Tirar do caso**: em um caso com mais de um relato, o botão **Tirar do caso** separa aquele relato em um caso novo na fila.

### Encaminhamento e parágrafo personalizado da empresa

Em [Configurações › Perfil da empresa](/pt/guide/console/settings/settings-company-profile), o interruptor **Enviar e-mail à equipe de segurança a cada relato** (ativo por padrão) permite desligar o encaminhamento quando a equipe trabalha só pela fila, e o campo de **parágrafo personalizado de resposta** (texto puro de até 500 caracteres, sem links) acrescenta uma orientação final fixa em todas as respostas e correções enviadas a quem relatou.

## Dicas e boas práticas

::: tip Dica
"Sem alerta" na verificação de links não é "seguro": só diz que nenhuma lista conhece os links.
:::

## Veja também

- [Dashboard de Triagem (E-mails Relatados)](/pt/guide/console/results/results-dashboards-triage)
- [Resultados do Assistente de Reporte](/pt/guide/console/results/results-assistant)
- [Dashboards de Resultados](/pt/guide/console/results/results-dashboards)
- [Criar e editar modelos com o Assistente de IA](/pt/guide/console/templates/templates-editor-and-ai)
