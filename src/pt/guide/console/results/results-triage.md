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

::: tip Passo a passo: ler um e-mail relatado com segurança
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

### Relatos com corpos diferentes

Quando os relatos de um caso não têm o mesmo corpo, a página avisa: leia cada corpo antes de decidir.

## Dicas e boas práticas

::: tip Dica
"Sem alerta" na verificação de links não é "seguro": só diz que nenhuma lista conhece os links.
:::

## Veja também

- [Resultados do Assistente](/pt/guide/console/results/results-assistant)
- [Dashboards de resultados](/pt/guide/console/results/results-dashboards)
