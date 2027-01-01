---
title: "Dashboards de Resultados"
tags:
  - Resultados
  - Dashboards
  - KPIs
---

# Dashboards de Resultados

> Analise indicadores de simulações, treinamentos, certificação, evolução, grupo empresarial, risco humano e triagem em 18 visões interativas com filtros e drill-down.

## O que esta página faz

A página de **Dashboards** é o centro analítico do PhishX. Ela consolida taxas de entrega, abertura, cliques, envio de dados, reporte de phishing, conclusão de treinamentos, risco humano e métricas de triagem em 18 visões acessíveis pelo menu lateral (`?view=`).

## Vídeo: ação principal passo a passo

::: tip Passo a passo em vídeo: Filtrar indicadores e explorar detalhes (drill-down)
O vídeo passo a passo final desta tela será publicado na Fase 7 (até 15/01/2027).
:::

## Tarefa principal: Filtrar indicadores e explorar detalhes (drill-down)

1. Selecione a visão desejada no menu sob **Dashboards** (ex.: **Principal**, **Simplificado**, **Certificação**, **Evolução**, **Risco humano** ou **Triagem**).
2. Abra a barra de **Filtros** para segmentar por período, campanha, departamento, equipe ou etiqueta.
3. Clique em qualquer barra, fatia ou métrica de um gráfico para abrir o **drill-down** detalhado dos eventos correspondentes.
4. Use o menu do gráfico para exportar imagens (PNG/SVG) ou tabelas para apresentações.

## Tarefas secundárias

### Conhecer as 18 visões disponíveis

Inclui **Principal**, **Personalizado**, **Simplificado**, **Grupo Empresarial** (dados processados consolidados entre as empresas do seu grupo empresarial ou parceiro, filtrados por período, objetivo e categoria e agrupáveis por subdomínio ou domínio), **Certificação**, **Ciclo**, **Pessoa**, **Gamificação**, **Benchmarking**, **Evolução**, **Entrega**, **Linha do Tempo**, **Respostas**, **Dispositivos**, **Locais**, **Segurança**, [**Risco humano**](/pt/guide/console/results/results-dashboards-human-risk) e [**Triagem**](/pt/guide/console/results/results-dashboards-triage).

### Ler a visão Risco humano e a visão Triagem

As visões **Risco humano** (`?view=human_risk`) e **Triagem** (`?view=triage`) têm guias completos dedicados: consulte [Dashboard de Risco Humano](/pt/guide/console/results/results-dashboards-human-risk) para pontuação de grupos (0–100), consulta auditada de pessoas, listas de remediação e API KPI, e [Dashboard de Triagem](/pt/guide/console/results/results-dashboards-triage) para métricas de 12 meses de e-mails relatados, tempo p90 de veredito e exportação agregada `.xlsx`.

### Exportar gráficos e dados tabulares

Cada gráfico permite exportação rápida no ícone de menu no canto superior direito do widget; no drill-down você pode filtrar colunas e exportar os registros.

### Personalizar visualmente qualquer painel e salvar na sua conta

Clique em **Personalizar painel** no cabeçalho de qualquer visão analítica (**Principal**, **Simplificado / Detalhes**, **Certificação**, **Ciclo**, **Evolução**, **Entrega**, **Detalhes por etapa**, **Linha do Tempo**, **Respostas**, **Recorrência**, **Dispositivos**, **Locais**, **Segurança**, **Gamificação** ou **Benchmarking**) para editar o layout:

1. **Combinar até 10 KPIs de múltiplos painéis:** Clique em **Adicionar KPI** para reunir indicadores de diferentes painéis e **KPIs personalizados** da empresa na mesma tela.
2. **Reordenar, redimensionar ou remover:** Arraste o cartão pela barra superior tracejada ou pela alça de 6 pontos (ou use as setas `←` / `→` e `Espaço` + setas do teclado), alterne entre meia largura e largura total ou remova cartões.
3. **Verificação de peso e dados processados por padrão:** O medidor verifica o peso das fontes combinadas e ativa **Dados processados** por padrão para manter o carregamento rápido.
4. **Salvar na conta ou restaurar padrão:** Clique em **Salvar na minha conta** para abrir sua versão automaticamente nos próximos acessos, ou use **Restaurar painel tradicional** a qualquer momento para voltar ao painel original.

### Modelos compartilhados (Empresa, Perfil e Parceiro) e Envios Executivos Agendados

1. **Explorar e aplicar modelos:** Clique em **Modelos** no cabeçalho para consultar layouts verificados por peso publicados para sua empresa, pelo Parceiro/MSSP ou pela PhishX. Use **Aplicar na minha conta** ou **Clonar no editor**. Seu layout pessoal na conta sempre prevalece sobre o modelo padrão da empresa, e o botão **Ver painel tradicional** permite consultar a visão original a qualquer momento.
2. **Publicar como modelo (supervisores da conta, Parceiros e Gestão):** No modo de edição visual, clique em **Publicar como modelo** para compartilhar o painel com toda a empresa (ou com empresas atendidas pelo Parceiro), restringir por perfil de acesso ou definir como modelo padrão para quem não personalizou a visão.
3. **Agendar envio executivo (Board Digest):** Em **Ações › Envios agendados**, programe um resumo semanal ou mensal com tabela executiva de KPIs no corpo do e-mail e instantâneo do painel em **PDF A4** anexo para até 25 destinatários verificados da organização.

### Drill-down completo e Gráfico Dinâmico (`Entrega`, `Principal` e `Evolução`)

Clique nos indicadores de **Entrega** (enviadas, entregues, motivos e status de falha), no primeiro bloco de **Principal** (*Contatos enviados*) e nos totais gerais, do período selecionado e de grupos em **Evolução** (mantendo o clique nas barras de períodos para trocar o período em foco) para inspecionar até 50.000 registros e agrupá-los no Gráfico Dinâmico (Pivot ECharts).

### Definir qual dashboard abre por padrão

Em **Configurações › Perfil da Empresa**, administradores podem definir qual visão do dashboard será aberta primeiro para os usuários.

## Dicas e boas práticas

::: tip Dica
Use a busca rápida (`Ctrl+K`) digitando diretamente o nome da visão (ex.: *Risco humano*, *Triagem* ou *Benchmarking*) para saltar direto para ela.
:::

## Veja também

- [Dashboard de Risco Humano](/pt/guide/console/results/results-dashboards-human-risk)
- [Dashboard de Triagem (E-mails Relatados)](/pt/guide/console/results/results-dashboards-triage)
- [Relatórios Humanos Executivos](/pt/guide/console/results/results-human-reports)
- [Eventos de Campanhas](/pt/guide/console/results/results-events)
- [Relatórios e Exportações](/pt/guide/console/results/results-reports)
- [Dashboards Personalizados](/pt/guide/console/results/results-custom-dashboard)
