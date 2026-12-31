---
title: "Sincronização de Diretório (Microsoft & Google)"
tags:
  - Sincronização
  - Microsoft Entra ID
  - Google Workspace
---

# Sincronização de Diretório (Microsoft & Google)

> Conecte o Microsoft Entra ID (Azure AD) ou Google Workspace para manter colaboradores, grupos e departamentos sincronizados automaticamente.

## O que esta página faz

Em **Pessoas › Sincronização**, você escolhe entre **Microsoft** e **Google**, configura permissões/grupos sincronizados e acompanha o histórico da última execução.

## Vídeo: ação principal passo a passo

::: tip Passo a passo em vídeo: Configurar sincronização com Microsoft ou Google
O vídeo passo a passo final desta tela será publicado na Fase 7 (até 15/01/2027).
:::

## Tarefa principal: Configurar sincronização com Microsoft ou Google

1. Escolha **Microsoft** ou **Google** no menu sob **Sincronização**.
2. Clique em **Editar**, informe credenciais/consentimento e selecione grupos, unidades organizacionais e mapeamento de atributos.
3. Salve e acompanhe o status de sincronização na tela principal.

## Tarefas secundárias

### Diagnosticar falhas de sincronização

Verifique registros ignorados em [Erros de Pessoas](/pt/guide/console/people/people-errors) e confira o consentimento do tenant.

### Ler o estado e o histórico da sincronização

A página mostra o **estado da sincronização** em palavras (em dia, com falha, expirando, desconectado), a última e a próxima execução e o **histórico** das execuções, sem consultar o Microsoft ou o Google ao abrir. Quando algo está errado, o bloco **O que fazer** explica a causa e oferece a ação que a resolve; uma execução que falhou abre a explicação em um painel lateral. **Verificar** consulta o provedor na hora e grava a resposta no estado.

### Confirmar uma remoção recusada

Uma sincronização que removeria uma parcela grande das pessoas é **recusada** e nada é gravado. Confira os números: se a remoção é esperada, use **Confirmar remoção** (exige permissão de escrita; a confirmação fica registrada na auditoria e vale só para aquela leitura do diretório). Se não é, corrija os grupos e domínios em **Editar**.

## Dicas e boas práticas

::: tip Dica
Sincronizar atributos de departamento, cargo e gestor habilita segmentação avançada nos dashboards.
:::

## Veja também

- [Listas de Pessoas e Importação](/pt/guide/console/people/people-lists)
- [Equipes e Estrutura de Pessoas](/pt/guide/console/people/people-teams)
- [Erros de Pessoas e Importação](/pt/guide/console/people/people-errors)
