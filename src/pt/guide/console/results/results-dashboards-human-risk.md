---
title: "Dashboard de Risco Humano"
tags:
  - Risco Humano
  - Dashboards
  - Privacidade
  - KPI API
---

# Dashboard de Risco Humano

> Acompanhe a pontuação de risco humano (0 a 100) por Departamento, Gestor ou Domínio, consulte pessoas com auditoria obrigatória, exporte totais e envie campanhas direcionadas por nível.

## O que esta página faz

**Resultados › Dashboards › Risco humano** mostra quanto risco cada grupo da organização carrega hoje, de 0 a 100 (quanto maior, maior o risco). Contam apenas simulações oficiais entregues à pessoa, com peso maior para eventos recentes, protegendo a privacidade por grupo (mínimo de 5 pessoas avaliadas).

## Vídeo: ação principal passo a passo

::: tip Passo a passo em vídeo: Analisar níveis de risco por grupo e exportar totais
O vídeo passo a passo final desta tela será publicado na Fase 7 (até 15/01/2027).
:::

## Tarefa principal: Analisar níveis de risco por grupo e exportar totais

1. Leia os cartões do topo: pessoas avaliadas, parcela no **nível médio ou acima**, pontuação média, treinamentos concluídos e variação desde o último registro semanal.
2. Em **Níveis por grupo**, alterne entre **Departamento**, **Gestor** ou **Domínio**, e abra **Números de cada grupo** para ver a tabela completa.
3. Consulte **Como é calculado** para revisar a fórmula e os limites de cada faixa de risco.
4. Use **Ações › Exportar os totais por grupo (.xlsx)** para baixar todos os agrupamentos sem expor pontuações individuais (as linhas por gestor exibem o nome ou e-mail do gestor).

## Tarefas secundárias

### Ver as pessoas de um nível e o cartão Risco na visão Pessoa

Por padrão o painel mostra somente grupos. Quando um administrador ativa **Mostrar a pontuação de cada pessoa** em [Perfil da Empresa](/pt/guide/console/settings/settings-company-profile), usuários com permissão de detalhes dos painéis podem:

1. Clicar em um nível (na lista da empresa, barra do gráfico ou número da tabela) para abrir o painel lateral de pessoas da maior para a menor pontuação (**Não avaliado** não abre lista).
2. Usar **Exportar estas pessoas (.xlsx)** (até 50.000 pessoas, exige permissão de exportar relatórios).
3. Clicar em uma pessoa para abrir **Dashboards › Pessoa** com o cartão **Risco**, mostrando a pontuação, os componentes e cada simulação que contou com seu peso e gravidade.

Cada consulta e exportação é gravada na auditoria antes da exibição; se o registro não puder ser gravado, a pontuação não é exibida.

### Enviar campanhas para pessoas de um nível de risco

Use uma [Lista de Resultados](/pt/guide/console/people/people-results) do tipo **Nível de risco** (as listas **Risco médio e acima** e **Risco alto e acima** são criadas automaticamente na primeira ativação). A lista é recalculada na hora do disparo e esvaziada imediatamente caso o administrador desative a exibição por pessoa.

### Regras de privacidade, API de KPI e My PhishX

- **Privacidade (k ≥ 5):** grupos aparecem a partir de 5 pessoas avaliadas; grupos que revelariam menos de 5 pessoas ao cruzar agrupamentos são somados em **Demais grupos**.
- **API de KPI:** `GET /api/v1/kpi/human_risk_1` (permissão `:export_reports`) retorna apenas totais da empresa, agrupamentos e tendência semanal, nunca pessoas individuais.
- **My PhishX:** em [Perfil da Empresa](/pt/guide/console/settings/settings-company-profile), o interruptor opcional **Mostrar a cada pessoa a própria pontuação no My PhishX** (desligado por padrão) permite que cada colaborador veja apenas o próprio nível e motivos, sem nomes de campanhas e sem listar simulações dos últimos 30 dias.

## Dicas e boas práticas

::: tip Dica
Esta visão não tem filtro de data nem de campanha: ela representa sempre a fotografia atual do risco humano da empresa.
:::

## Veja também

- [Dashboards de Resultados](/pt/guide/console/results/results-dashboards)
- [Listas de Resultados](/pt/guide/console/people/people-results)
- [Relatórios Humanos Executivos](/pt/guide/console/results/results-human-reports)
- [Perfil da Empresa](/pt/guide/console/settings/settings-company-profile)
