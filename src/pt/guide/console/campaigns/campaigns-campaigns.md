---
title: "Campanhas (Criar e Gerenciar)"
tags:
  - Campanhas
  - Criar Campanha
  - Simulação
  - Comunicação
---

# Campanhas (Criar e Gerenciar)

> Crie, agende e acompanhe campanhas de simulação de phishing, treinamento e comunicação em um fluxo guiado por etapas.

## O que esta página faz

A tela **Campanhas** é onde você cria novos disparos (do zero, por clonagem, a partir de uma Sugestão ou de um Campaign Pack de IA) e acompanha o ciclo de vida de cada campanha da empresa.

## Vídeo: ação principal passo a passo

::: tip Passo a passo em vídeo: Criar e agendar uma campanha passo a passo
O vídeo passo a passo final desta tela será publicado na Fase 7 (até 15/01/2027).
:::

## Tarefa principal: Criar e agendar uma campanha passo a passo

1. Em **Campanhas › Campanhas**, clique em **Novo** e escolha o objetivo (**Simulação** ou **Comunicação**).
2. Na etapa **Configurações**, defina nome, remetente/domínio, canal (e-mail, Teams, Slack, WhatsApp/Telegram) e opções de rastreamento.
3. Na etapa **Modelos**, selecione os modelos da jornada (mensagem, página de simulação, treinamento, quiz e certificado).
4. Na etapa **Público e Agendamento**, escolha as listas de pessoas (incluindo listas dinâmicas por **Nível de risco**), defina data/hora de início e janela de entrega distribuída.
5. Revise o resumo, clique em **Salvar / Enviar** e confirme a ação.

## Tarefas secundárias

### Direcionar campanhas por nível de risco humano

Quando a empresa exibe a pontuação individual de risco, selecione uma [Lista de Resultados](/pt/guide/console/people/people-results) do tipo **Nível de risco** (como **Risco médio e acima** ou **Risco alto e acima**): o público é calculado dinamicamente no momento do disparo sem expor nomes no formulário.

### Criar lista de acompanhamento a partir dos resultados da campanha

Nas ações da campanha, escolha **Nova lista** (`/campaigns/lists/new/:id`) para agrupar automaticamente quem clicou, enviou dados ou ainda não concluiu o treinamento.

### Clonar uma campanha ou criar a partir de um Campaign Pack de IA

Use **Clonar** para repetir uma campanha bem-sucedida com novo público/data, ou gere pacotes completos em [Campaign Packs (IA)](/pt/guide/console/aifeatures/ai-campaign-packs) e materialize direto neste formulário.

### Enviar campanha para fluxo de aprovação

Se sua empresa exige aprovação prévia, tanto novas campanhas quanto agendamentos reiniciados passam por [Aprovações de Campanhas](/pt/guide/console/campaigns/campaigns-approvals) antes do disparo.

## Dicas e boas práticas

::: tip Dica
Antes de enviar para toda a empresa, faça um teste com uma lista piloto interna para validar entrega e visualização.
:::

## Veja também

- [Sugestões de Campanhas](/pt/guide/console/campaigns/campaigns-suggestions)
- [Campanhas Recorrentes](/pt/guide/console/campaigns/campaigns-recurring)
- [Criar e editar modelos com o Assistente de IA](/pt/guide/console/templates/templates-editor-and-ai)
- [Listas de Pessoas e Importação](/pt/guide/console/people/people-lists)
- [Listas de Resultados](/pt/guide/console/people/people-results)
