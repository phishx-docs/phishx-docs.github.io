---
title: "Verificação em duas etapas (2FA)"
tags:
  - 2FA
  - MFA
  - Segurança
---

# Verificação em duas etapas (2FA)

> Confirme sua identidade inserindo o código temporário de 6 dígitos gerado pelo seu aplicativo autenticador.

## O que esta página faz

A verificação em duas etapas protege contas administrativas exigindo um código TOTP temporário além da senha.

## Vídeo: ação principal passo a passo

::: tip Passo a passo em vídeo: Validar o código de verificação
O vídeo passo a passo final desta tela será publicado na Fase 7 (até 15/01/2027).
:::

## Tarefa principal: Validar o código de verificação

1. Abra seu aplicativo autenticador (Microsoft Authenticator, Google Authenticator ou compatível).
2. Digite o código de **6 dígitos** no campo único (aceita zeros à esquerda e colar diretamente).
3. Clique em **Confirmar** para concluir o acesso.

## Tarefas secundárias

### O código não está sendo aceito

Verifique se a data e hora do celular estão em sincronização automática. Códigos TOTP expiram a cada 30 segundos.

### Troquei de celular ou perdi o autenticador

Solicite a um administrador da sua empresa o reset do 2FA em **Usuários**.

## Dicas e boas práticas

::: tip Dica
O campo suporta preenchimento automático (`one-time-code`) e colagem direta do código copiado.
:::

## Veja também

- [Entrar no console PhishX](/pt/guide/console/auth/auth-login)
- [Perfil do Usuário](/pt/guide/console/users/users-profile)
