---
title: Entrega de E-mail
tags:
  - Requisitos
  - E-mail
  - Microsoft
  - Google
---

# Entrega de E-mail

::: tip Dica
Atualização: 20261230. A PhishX envia e-mails a partir de **IPs fixos e exclusivos**. Inclua **todos** os 6 IPs de
e-mail da página [IPs](/pt/guide/requirements/ips#provedores-de-e-mail) nas suas configurações, inclusive os dois IPs de
envio direto (`34.95.160.116`, `34.95.230.108`) e os dois IPs dedicados do **PhishX MTA** (`35.247.220.234`, `35.199.92.221`, com PTR/FCrDNS `mta1.phishx.io` e `mta2.phishx.io`).
:::

## Resumo

1. Copie nossas informações:
   - IPs de e-mail: [IPs](/pt/guide/requirements/ips#provedores-de-e-mail)
   - Domínios: [Domínios](/pt/guide/requirements/domains)
2. Configure o seu ambiente:
   - **Microsoft 365**: Política de entrega avançada (recomendado) e Filtro de conexão.
   - **Google Workspace**: Gateway de entrada (recomendado) e lista de remetentes aprovados.
3. Verifique: envie uma campanha de validação e confira os cabeçalhos da mensagem recebida.

## Como a PhishX envia

| Destino                                                                            | Como a mensagem chega                                                                       | IPs de origem                     |
| :--------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------ | :-------------------------------- |
| **PhishX MTA** (SMTP tradicional via MX, com PTR/FCrDNS dedicado e TLS 1.3 PQC)    | Pelo caminho MX tradicional da sua organização (SEG, M365, Google, On-Prem), porta 25 + TLS | `35.247.220.234` (`mta1.phishx.io`) e `35.199.92.221` (`mta2.phishx.io`) |
| **Envio direto** (Microsoft 365 e Google Workspace, quando ativado)                | Direto no Microsoft 365 ou no Google Workspace da sua organização, porta 25, sempre com TLS | `34.95.160.116` e `34.95.230.108` |
| **Provedor de e-mail** (SendGrid)                                                  | Pelo nosso provedor de e-mail, a partir de IPs exclusivos da PhishX                         | 2 IPs SendGrid (`168.245.39.85` e `149.72.191.22`) em [IPs](/pt/guide/requirements/ips#provedores-de-e-mail) |

A forma de envio (`SendGrid`, `PhishX Direct`, `PhishX MTA` ou `Hybrid`) é definida na configuração da sua empresa na PhishX. As mensagens do **PhishX MTA** saem com **PTR/FCrDNS dedicado** (`mta1.phishx.io` / `mta2.phishx.io`), **STARTTLS** com preferência pós-quântica (`X25519MLKEM768`), **DKIM** assinado no domínio remetente e **SPF alinhado** (`bounces.<dominio>` para domínios PhishX ou `pxm.<dominio>` via 3 entradas CNAME para domínios próprios). Todos os IPs de envio são fixos.

::: warning Atenção
Se a sua organização permitia os IPs antigos de envio direto da PhishX (IPs que mudavam), substitua-os pelos dois IPs
fixos acima.
:::

## Microsoft 365

### 1. Política de entrega avançada (recomendado)

Garante que as simulações não sejam filtradas, movidas para quarentena ou removidas (ZAP), e que os links não
sejam bloqueados. Uma mensagem é reconhecida quando **um domínio** e **um IP de envio** da política coincidem com
os da mensagem.

1. Acesse o **Microsoft Defender**: **E-mail e colaboração** -> **Políticas e regras** -> **Políticas de ameaças** ->
   **Entrega avançada** -> **Simulação de phishing**.

   [Microsoft Defender](https://security.microsoft.com/advanceddelivery)

2. Em **Domínios**, adicione os nossos domínios de remetente [Domínios](/pt/guide/requirements/domains#separado-por-linhas)
   e os domínios da tabela [FQDN - MAIL FROM](/pt/guide/requirements/domains#fqdn-mail-from).

3. Em **IPs de envio**, adicione **todos** os IPs de e-mail: [IPs](/pt/guide/requirements/ips#provedores-de-e-mail).

4. Clique em **Salvar**.

Passo a passo com imagens: [Política de entrega avançada](/pt/guide/requirements/microsoft-defender/advanced_delivery).

::: tip Limites do portal
O portal aceita até **50 domínios** e **10 IPs de envio**. Os nossos IPs de e-mail cabem nesse limite. As duas listas de domínios somam 50 itens, o máximo do portal: se faltar
espaço, priorize os domínios usados nas suas campanhas.
:::

Se a sua política já existe, inclua os IPs de envio direto e do PhishX MTA pelo PowerShell:

```powershell
Connect-ExchangeOnline
Get-ExoPhishSimOverrideRule | Set-ExoPhishSimOverrideRule -AddSenderIpRanges 34.95.160.116,34.95.230.108,35.247.220.234,35.199.92.221
Get-ExoPhishSimOverrideRule | Format-List Domains,SenderIpRanges
```

[Referência](https://learn.microsoft.com/pt-br/defender-office-365/advanced-delivery-policy-configure)

### 2. Filtro de conexão

Adicione **todos** os IPs de e-mail na **Lista de IPs Permitidos** do filtro de conexão padrão.

Passo a passo: [Filtro de conexão](/pt/guide/requirements/microsoft-365/connection_filter).

### 3. Conector de parceiro (opcional)

Use somente se a sua organização exigir que remetentes externos sejam identificados por um conector, ou que a PhishX seja tratada como organização parceira. Com IPs fixos, o conector pode identificar a
PhishX **pelo IP de origem**:

1. **Fluxo de e-mails** -> **Conectores** -> **Adicionar um conector**.
2. **Conexão de**: **Organização parceira**.
3. **Autenticando e-mail enviado**: **Pelo endereço IP de origem**, com `34.95.160.116`, `34.95.230.108`, `35.247.220.234` e `35.199.92.221`.
4. **Restrições de segurança**: **Rejeitar mensagens de e-mail se não forem enviadas por TLS**.

Passo a passo com imagens: [Conectores](/pt/guide/requirements/microsoft-365/connectors).

::: warning Filtragem aprimorada para conectores
Ative a **Filtragem aprimorada** (_Enhanced Filtering_) somente se o registro MX do seu domínio **não** apontar para o
Microsoft 365 (por exemplo, um gateway de e-mail antes do Microsoft 365). Não adicione os IPs da PhishX à lista de
IPs ignorados.
:::

### 4. Gateways (SEG: Proofpoint, Mimecast, Cisco ESA, FortiMail) e firewalls próprios

Se houver um gateway de e-mail (SEG) ou firewall antes da caixa postal:
- Adicione os IPs de e-mail (incluindo `35.247.220.234` e `35.199.92.221` do PhishX MTA, e `34.95.160.116` / `34.95.230.108` para envio direto) na **IP Allow / Safe List** e isente-os de greylisting e anti-spoofing/impersonation.
- Em regras baseadas em **Envelope-From (`MAIL FROM`)**, permita também o subdomínio de retorno (`bounces.<dominio>` / `*.<dominio>`, ou `pxm.<seu-dominio>` para domínios próprios via 3-CNAME).
- Configure bypass de **URL Rewriting / Click-Time Protection** e **Attachment Sandbox** para nossos IPs/domínios, evitando falsos cliques automáticos nos relatórios.
- Em ambientes **Microsoft 365 atrás de SEG**, habilite **Enhanced Filtering for Connectors (Skip Listing)** no conector de entrada do M365 para preservar o IP real da PhishX para a política de Entrega Avançada.

## Google Workspace

Use **um** dos dois caminhos abaixo para os IPs. O Google ignora a lista de e-mails permitidos para um IP que também
esteja na lista de gateways de entrada.

### 1. Gateway de entrada (recomendado)

Com os nossos IPs como gateway de entrada, o Gmail trata esses IPs como parte do seu fluxo de e-mail: em vez deles,
avalia (SPF e spam) o IP anterior registrado nos cabeçalhos `Received` da mensagem. Esta configuração vale para todo
o domínio.

1. Acesse o **Google Admin Console**: **Apps** -> **Google Workspace** -> **Gmail** -> **Spam, phishing e malware**.

   [Spam, phishing e malware](https://admin.google.com/ac/apps/gmail/spam)

2. Em **Gateway de entrada**, clique em **Configurar** (ou **Editar**).

3. Em **IPs de gateway**, adicione **todos** os IPs de e-mail: [IPs](/pt/guide/requirements/ips#separado-por-linhas).

4. Nas opções:
   - **Rejeitar todos os e-mails que não forem de IPs de gateway**: deixe **desmarcada**. Marcada, ela recusa os e-mails de **todos** os
     outros remetentes da sua organização.
   - **Detectar automaticamente o IP externo**: mantenha como está hoje na sua organização.
   - **Desativar a avaliação de spam do Gmail em e-mails deste gateway; usar somente o valor do cabeçalho**: deixe
     **desmarcada**; a PhishX não envia cabeçalho de pontuação de spam.

5. A opção **Exigir TLS para conexões dos gateways de e-mail listados acima** é opcional.

6. Clique em **Salvar**. A alteração pode levar até 24 horas.

Passo a passo com imagens: [Gateways de Entrada](/pt/guide/requirements/google-workspace/inbound_gateway).

[Referência](https://support.google.com/a/answer/60730)

### 2. Lista de e-mails permitidos (alternativa)

Use no lugar do gateway de entrada, e não junto com ele: [E-mails Permitidos](/pt/guide/requirements/google-workspace/e-mail_whitelist).

### 3. Remetentes aprovados

Crie a lista **PhishX** com os nossos domínios e ignore os filtros de spam para ela: [Spam](/pt/guide/requirements/google-workspace/spam).

## Verificação

Envie uma campanha de validação para uma caixa de teste e abra os cabeçalhos da mensagem recebida.

**Microsoft 365** (Outlook: **Arquivo** -> **Propriedades**, ou o [Analisador de cabeçalhos](https://mha.azurewebsites.net/)):

- `Authentication-Results`: `dkim=pass` com `header.d=` igual ao domínio do remetente.
- `compauth=pass`.
- Com a entrega avançada configurada, a mensagem chega à **Caixa de Entrada** e não gera alerta.

**Google Workspace** (Gmail: **Mostrar original**):

- Envio direto: `DKIM: 'PASS'` com o domínio do remetente (o SPF não é avaliado quando os nossos IPs estão no gateway de entrada).
- A mensagem chega à **Caixa de Entrada**, sem o aviso de mensagem suspeita.

Se algo não funcionar, envie os cabeçalhos completos para o time de [Customer Success](mailto:cs@phishx.io).
