---
title: Estado e alertas da sincronização
tags:
  - Integrações
  - Microsoft
  - Google
  - Sincronização
---

# Estado e alertas da sincronização

A PhishX lê o diretório da sua empresa (**Microsoft Entra ID** ou **Google Workspace**) aos sábados, na frequência escolhida, e atualiza as listas importadas. Esta página explica o que cada estado e cada alerta significa e o que fazer.

O estado, a última e a próxima execução e o histórico ficam em **Pessoas** e **Sincronia**, em **Microsoft** ou **Google**.

## O que cada estado significa

| Estado              | O que significa                                                         | O que fazer                                                                                                     |
| :------------------ | :---------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------- |
| **Em dia**          | A última sincronização foi concluída.                                   | Nada.                                                                                                           |
| **Expirando**       | O segredo do aplicativo Microsoft expira em até 30 dias.                | [Renovar o segredo](#renovar-o-segredo-do-aplicativo-microsoft).                                                |
| **Expirado**        | O segredo do aplicativo Microsoft expirou. A Microsoft recusa o acesso. | [Renovar o segredo](#renovar-o-segredo-do-aplicativo-microsoft).                                                |
| **Desconectado**    | A Microsoft ou o Google recusou o acesso concedido à PhishX.            | [Conectar de novo](#conectar-de-novo).                                                                          |
| **Com falha**       | A última sincronização não foi concluída, ou removeria pessoas demais.  | Ler **O que fazer** na página. Se for uma remoção, [conferir e confirmar](#confirmar-uma-remocao).              |
| **Atrasada**        | A data prevista passou e a sincronização não foi executada.             | Clicar em **Ações** e **Verificar**. Se continuar, escrever para [support@phishx.io](mailto:support@phishx.io). |
| **Nunca executada** | O diretório está conectado e ainda não foi sincronizado.                | Clicar em **Ações** e **Importar**, ou aguardar o próximo sábado.                                               |

Quando uma sincronização falha, as listas importadas continuam como estavam na última sincronização concluída: quem entrou na empresa depois disso não aparece nelas, e quem saiu continua nelas.

## Os alertas por e-mail

::: tip Ativação gradual
O envio dos alertas é ativado pela PhishX aos poucos. Enquanto ele não estiver ativo no seu ambiente, acompanhe o estado na página de sincronia.
:::

| Alerta                                 | Quando é enviado                                                                                                 | O que fazer                                                      |
| :------------------------------------- | :--------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------- |
| **O segredo expira em … dias**         | 30, 14, 7 e 1 dias antes da data e no dia em que ele expirou.                                                    | [Renovar o segredo](#renovar-o-segredo-do-aplicativo-microsoft). |
| **A sincronização falhou**             | Quando uma sincronização agendada falha por um motivo que a empresa pode resolver. Repetido depois de 4 semanas. | Seguir **O que fazer** no e-mail.                                |
| **A sincronização removeria …**        | Quando uma sincronização foi recusada porque removeria pessoas demais.                                           | [Conferir e confirmar](#confirmar-uma-remocao).                  |
| **A sincronização voltou a funcionar** | Na primeira sincronização concluída depois de um alerta.                                                         | Nada.                                                            |

Para escolher quem recebe, ir em **Pessoas** e **Sincronia**, clicar em **Ações** e **Editar** e preencher **Alertas**:

- **Enviar alertas**: desligado, ninguém recebe e-mail; a página continua mostrando o estado.
- **Endereços de alerta**: endereços separados por vírgula. Vazio, os alertas vão para os administradores da empresa na PhishX.

## Renovar o segredo do aplicativo Microsoft

1. Acessar **App registrations** e escolher o **aplicativo** conectado à PhishX em: [App registrations](https://portal.azure.com/#view/Microsoft_AAD_RegisteredApps/ApplicationsListBlade).

2. Acessar **Certificates & secrets**, clicar em **New client secret** e escolher a validade.

3. Copiar o **Value** do novo segredo.

   OBS: A Microsoft mostra o **Value** uma única vez. O **Secret ID** não serve.

4. Acessar o **Assistente para Consentimento da PhishX** e informar os mesmos dados da primeira conexão, com o novo segredo. O passo a passo está em [Microsoft Sync - Assistente](../microsoft-sync/helper/).

5. Conceder o **consentimento** com um administrador da Microsoft.

6. Na PhishX, ir em **Pessoas**, **Sincronia** e **Microsoft**. Clicar em **Ações** e **Verificar**: o estado e a nova data de validade são atualizados.

7. (Opcionalmente) Clicar em **Ações** e **Importar** para não esperar o próximo sábado.

Depois disso o segredo antigo pode ser removido do aplicativo.

## Conectar de novo

- **Microsoft**: percorrer de novo o [Assistente](../microsoft-sync/helper/). Ele termina com o consentimento de um administrador da Microsoft.
- **Google**: ir em **Pessoas**, **Sincronia** e **Google**, clicar em **Ações** e **Autenticar** com uma conta de administrador do Google Workspace. O passo a passo está em [Google Sync - Configurações](../google-sync/settings/).

## Confirmar uma remoção

Uma sincronização que removeria mais de 30 % das pessoas importadas é recusada, em diretórios com 20 pessoas ou mais. Nada é gravado: ninguém é removido nem adicionado até a decisão de um administrador.

1. Ir em **Pessoas** e **Sincronia**, em **Microsoft** ou **Google**.

2. Conferir os números: quantas pessoas havia e quantas seriam removidas.

3. Se a remoção **é esperada** (um grupo ou um domínio saiu da escolha, o filtro de licenças mudou), clicar em **Confirmar remoção**.

   Se a remoção **não é esperada**, clicar em **Ações** e **Editar** e corrigir os domínios e grupos. A próxima sincronização lê o diretório de novo.

A confirmação exige permissão de escrita, vale só para aquela leitura do diretório e fica registrada na auditoria com o seu usuário. Se o diretório for lido de novo e os números mudarem, a remoção é recusada outra vez.
