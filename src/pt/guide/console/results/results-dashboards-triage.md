---
title: "Dashboard de Triagem (E-mails Relatados)"
tags:
  - Triagem
  - E-mails Relatados
  - Dashboards
  - SOC
---

# Dashboard de Triagem (E-mails Relatados)

> Acompanhe volume de casos reportados, tempos p90 de veredito, histórico de 12 meses, top 20 relatores, concordância da verificação de links e exportação agregada sem PII.

## O que esta página faz

**Resultados › Dashboards › Triagem** apresenta indicadores consolidados da fila de [E-mails relatados](/pt/guide/console/results/results-triage), permitindo à equipe de segurança acompanhar volume de ameaças, agilidade de resposta e qualidade da classificação ao longo dos últimos 12 meses.

## Vídeo: ação principal passo a passo

::: tip Passo a passo em vídeo: Analisar métricas de triagem e exportar resumo
O vídeo passo a passo final desta tela será publicado na Fase 7 (até 15/01/2027).
:::

## Tarefa principal: Analisar métricas de triagem e exportar resumo

1. Escolha o recorte no seletor de período (**7d**, **30d**, **90d** ou **Tudo**) ou clique em **Atualizar** para reler os indicadores mais recentes.
2. Leia os cartões do topo com totais do período: casos recebidos, abertos, **Maliciosos**, **Spam**, **Seguros** e tempo **p90 de veredito**.
3. Inspecione a tabela de **histórico de 12 meses**, o ranking **Top 20 relatores** e a **concordância entre verificação de links e veredito**.
4. Clique em **Exportar (.xlsx)** (requer permissão de exportar relatórios) para baixar os números agregados sem dados pessoais, ou abra direto a fila em **E-mails relatados**.

## Tarefas secundárias

### Atalho direto para operar a fila de casos

Use o link direto para [E-mails relatados](/pt/guide/console/results/results-triage) para assumir casos pendentes, aplicar vereditos em massa, mesclar duplicatas ou transformar um relato em rascunho de simulação.

### Exportação agregada sem PII e integração SIEM

A planilha `.xlsx` desta visão contém somente totais agregados e série histórica, sem dados pessoais de relatores. Para consumo automatizado em SIEM, o endpoint `GET /api/v1/company/events/reports` também retorna o resumo de triagem de cada relato.

## Dicas e boas práticas

::: tip Dica
Compare o tempo p90 de veredito entre 7d e 90d para medir ganho operacional após adotar ações em massa na fila.
:::

## Veja também

- [E-mails relatados](/pt/guide/console/results/results-triage)
- [Dashboards de Resultados](/pt/guide/console/results/results-dashboards)
- [Resultados do Assistente de Reporte](/pt/guide/console/results/results-assistant)
- [Perfil da Empresa](/pt/guide/console/settings/settings-company-profile)
