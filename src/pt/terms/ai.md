---
lastUpdated: false
---

# Política de IA

::: tip Resumo

- O uso de IA na plataforma é **opcional** e pode ser desativado por completo em cada ambiente.
- Os dados das organizações clientes **não são utilizados para treinar modelos** de IA.
- A IA **sugere**; pessoas autorizadas **revisam e decidem**.
- Toda atividade de IA possui **registro auditável**, disponível para consulta e exportação.

:::

## 1. Visão Geral e Compromisso

A PhishX adota uma abordagem de **Segurança e Privacidade desde a Concepção** (_Security & Privacy by Design_) no desenvolvimento e na disponibilização de recursos de Inteligência Artificial Generativa (IA Generativa) em sua plataforma SaaS.

Esta política estabelece as diretrizes de governança, proteção de dados, limitações de uso, auditoria e transparência sobre como a IA é utilizada na plataforma, de modo a preservar a confidencialidade e a integridade dos dados das organizações clientes.

As diretrizes aqui descritas tomam como referência a Lei Geral de Proteção de Dados (LGPD, Lei nº 13.709/2018), o Regulamento Geral sobre a Proteção de Dados (GDPR), a norma ISO/IEC 42001, o _NIST AI Risk Management Framework_ e o _OWASP Top 10 for LLM Applications_.

## 2. Escopo e Papéis

Esta política aplica-se a todos os recursos da plataforma PhishX que utilizam modelos de IA Generativa, em todos os ambientes (_tenants_) de organizações clientes.

No tratamento de dados pessoais realizado por esses recursos:

- **Organização cliente:** atua como **controladora** dos dados e decide se os recursos de IA serão utilizados em seu ambiente.
- **PhishX:** atua como **operadora**, tratando os dados conforme as instruções da organização cliente e o contrato vigente.
- **Provedores de IA:** atuam como **suboperadores**, processando os dados exclusivamente para executar as requisições enviadas pela PhishX.

## 3. Provedores de IA e Modelos

A PhishX integra-se, por meio de APIs seguras, a provedores globais de IA que mantêm certificações independentes de segurança (como SOC 2 Tipo II e ISO/IEC 27001) e termos comerciais de proteção de dados:

| Provedor                             | Modelos e serviços                                                                          | Finalidade na plataforma                                                                                                                                                                                                                                                                                                                                                                           | Compromissos de dados do provedor                                                                                                                                                                                |
| ------------------------------------ | ------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **OpenAI**                           | Modelos da família GPT (por exemplo, GPT-6) e modelos de fala (como o Whisper)              | Geração, análise e tradução de texto; criação e revisão de políticas, cartilhas, comunicados, módulos de treinamento e roteiros de vídeo/animação; planejamento de campanhas, temas e simulações direcionadas; análise executiva de resultados; transcrição de áudio                                                                                                                               | [Privacidade corporativa](https://openai.com/enterprise-privacy/)                                                                                                                                                |
| **Microsoft (Azure OpenAI Service)** | Modelos hospedados no ambiente corporativo do Azure                                         | Geração, análise e tradução de texto                                                                                                                                                                                                                                                                                                                                                               | [Dados, privacidade e segurança](https://learn.microsoft.com/legal/cognitive-services/openai/data-privacy)                                                                                                       |
| **Anthropic**                        | Modelos da família Claude                                                                   | Geração, análise e tradução de texto; criação, revisão e adaptação de políticas, cartilhas, comunicados, módulos de treinamento e roteiros de vídeo/animação; verificação automatizada de qualidade visual; planejamento de campanhas, temas e simulações direcionadas; análise executiva de resultados; análise de mercado com base em informações públicas, com pesquisa na web e fontes citadas | [Termos comerciais](https://www.anthropic.com/legal/commercial-terms) e [central de confiança](https://trust.anthropic.com/)                                                                                     |
| **Google (Vertex AI)**               | Modelos de geração de imagens Gemini (família Nano Banana)                                  | Geração de ilustrações, poses de mascote e ativos visuais para vídeos educativos, cartilhas, treinamentos e templates                                                                                                                                                                                                                                                                              | [Governança de dados de IA generativa](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/data-governance) e [adendo de processamento de dados](https://cloud.google.com/terms/data-processing-addendum) |
| **ElevenLabs**                       | Modelos de síntese de voz (_text-to-speech_) e de reconhecimento de fala (_speech-to-text_) | Narração de vídeos e animações; transcrição de áudio e vídeo; geração de legendas                                                                                                                                                                                                                                                                                                                  | [Acordo de processamento de dados](https://elevenlabs.io/dpa) e [central de conformidade](https://compliance.elevenlabs.io/)                                                                                     |
| **Higgsfield**                       | Modelos de geração de imagens e vídeos disponíveis em sua plataforma                        | Geração de imagens para conteúdos de treinamento e templates; geração de vídeos                                                                                                                                                                                                                                                                                                                    | [Termos de serviço](https://higgsfield.ai/terms) e [política de privacidade](https://higgsfield.ai/privacy)                                                                                                      |

Os casos de uso atendidos por esses provedores estão descritos na [seção 8](#_8-casos-de-uso-autorizados-de-ia).

Além dos provedores de IA acima, a renderização de vídeos educativos, _motion graphics_ e animações 3D é executada pela própria infraestrutura da PhishX em máquinas virtuais GPU efêmeras e isoladas no Google Cloud (Estados Unidos — `us-central1` — e Brasil — `southamerica-east1`), sem acesso externo à internet, sem armazenamento persistente na máquina virtual e com exclusão automática após o término de cada lote (ver [seção 5, item 7](#_5-protecao-de-dados-e-garantias-de-nao-treinamento)).

O modelo utilizado em cada recurso é definido pela PhishX com base em critérios de segurança, qualidade e desempenho, e fica registrado na auditoria de cada execução (ver [seção 10](#_10-auditoria-e-rastreabilidade)).

## 4. Conformidade com Políticas de APIs de Terceiros

### Requisitos de Uso Limitado do Google (_Google Limited Use_)

Em conformidade com a [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), incluindo os requisitos de Uso Limitado (_Limited Use_), a PhishX declara publicamente:

> **Declaração de Conformidade de Dados:**
> _"The use and transfer of raw or derived user data received from Google Workspace APIs will adhere to the Google API Services User Data Policy, including the Limited Use requirements."_
>
> **Tradução:** O uso e a transferência de dados de usuários, brutos ou derivados, recebidos das APIs do Google Workspace obedecerão à _Google API Services User Data Policy_, incluindo os requisitos de Uso Limitado.

Os dados obtidos por meio das APIs do Google Workspace **não são utilizados para desenvolver, aprimorar ou treinar modelos de IA ou de aprendizado de máquina generalizados**, e a eles se aplicam integralmente as garantias da [seção 5](#_5-protecao-de-dados-e-garantias-de-nao-treinamento).

## 5. Proteção de Dados e Garantias de Não Treinamento

A PhishX aplica as seguintes garantias a todos os dados processados por recursos de IA:

1. **Sem treinamento de modelos:** Nenhum dado bruto, contexto institucional, dado pessoal, resultado de campanha ou simulação, ou metadado proveniente das organizações clientes é utilizado para treinar, retreinar ou realizar ajuste fino (_fine-tuning_) de modelos de IA, sejam eles da PhishX ou de terceiros (OpenAI, Microsoft, Anthropic, Google, ElevenLabs, Higgsfield ou outros).

2. **Isolamento entre clientes:** Os dados enviados em uma requisição de IA são utilizados exclusivamente para responder à solicitação da organização que a originou, e nunca são compartilhados com outros clientes ou ficam acessíveis a eles. Os comparativos de mercado (_benchmarking_) exibidos na plataforma utilizam apenas médias estatísticas agregadas e anonimizadas, que não permitem identificar organizações ou pessoas.

3. **Minimização de dados:** Cada recurso envia ao provedor apenas as informações necessárias para executar a tarefa solicitada. Os recursos de análise e planejamento utilizam indicadores agregados, sem dados pessoais. Mesmo sem identificar pessoas, esses indicadores são tratados como informação confidencial da organização cliente e recebem todas as garantias desta seção.

4. **Criptografia:** Todas as chamadas de API para os provedores de IA são criptografadas em trânsito (TLS).

5. **Retenção pelos provedores:** Os provedores processam os dados apenas para executar a requisição. Quando houver retenção, ela é temporária, limitada ao prazo previsto nos termos comerciais de cada provedor e destinada exclusivamente a fins de segurança e prevenção de abuso, sem uso para treinamento de modelos.

6. **Registros na PhishX:** Os _prompts_, as respostas e os metadados de cada execução são armazenados na trilha de auditoria do ambiente da organização cliente (ver [seção 10](#_10-auditoria-e-rastreabilidade)), com o mesmo isolamento, controle de acesso e proteção aplicados aos demais dados da plataforma.

7. **Transferência internacional:** O processamento pelos provedores de IA pode ocorrer fora do país de origem dos dados. Da mesma forma, o processamento próprio da PhishX para renderização de vídeos educativos, _motion graphics_ e animações 3D pode ser executado em máquinas virtuais GPU efêmeras e isoladas da PhishX no Google Cloud nos Estados Unidos (`us-central1`) ou no Brasil (`southamerica-east1`), acessando apenas arquivos da respectiva organização por meio de URLs assinadas de curta duração, em rede privada sem acesso externo à internet e com exclusão automática da máquina após o término ou prazo limite da tarefa. Em todos esses casos, a transferência internacional é amparada pelas salvaguardas contratuais previstas na legislação aplicável (LGPD e GDPR).

## 6. Arquitetura de Prompts e Mitigação de Riscos

Para proteger a plataforma e seus usuários contra ameaças conhecidas em soluções de IA, como injeção de _prompt_ (_prompt injection_), _jailbreak_, exfiltração de dados e envenenamento de dados (_data poisoning_), a PhishX implementa:

- **Prompts fechados e controlados:** A plataforma não oferece interfaces de chat aberto a usuários finais ou administradores. As instruções de sistema (_system prompts_) são predefinidas no _backend_ e restritas ao escopo operacional de cada recurso.

- **Conteúdo externo tratado como dado:** Textos informados pelo usuário e materiais de referência (como páginas públicas, arquivos PDF, DOCX e imagens de referência) são tratados como dados a serem processados, e não como instruções ao modelo.

- **Validação de entradas e saídas:** O conteúdo enviado e as respostas geradas são validados e sanitizados para que apenas o conteúdo necessário seja retornado, prevenindo o vazamento de instruções de sistema e a exposição indevida de dados.

- **Privilégio mínimo:** Os recursos de IA não executam ações administrativas de forma autônoma. Toda ação com efeito no ambiente depende da confirmação de um usuário autorizado (ver [seção 9](#_9-supervisao-humana-e-limitacoes)).

- **Gerenciamento seguro de credenciais:** As chaves de acesso (_API keys_) dos provedores de IA são armazenadas em cofres de segredos criptografados na infraestrutura da PhishX, sob Controle de Acesso Baseado em Funções (RBAC), e nunca são expostas ao cliente ou ao navegador.

- **Sem treinamento com dados de clientes:** Como os dados das organizações clientes não são utilizados para treinar modelos, não há vetor de envenenamento de dados de treinamento a partir do uso da plataforma.

## 7. Controle do Cliente e Uso Opcional

- **Ativação opcional:** O uso de qualquer funcionalidade de IA Generativa na plataforma PhishX é **totalmente opcional**.

- **Desativação global:** As organizações clientes têm autonomia para desativar todos os recursos de IA em seu ambiente (_tenant_) por meio das configurações de governança da plataforma. Com os recursos desativados, nenhum dado do ambiente é enviado aos provedores de IA, e os relatórios executivos são gerados sem as seções produzidas por IA.

- **Controle de acesso:** O uso dos recursos de IA respeita os perfis e as permissões configurados pela organização cliente na plataforma.

## 8. Casos de Uso Autorizados de IA

A IA Generativa na PhishX é restrita à otimização de fluxos de trabalho, à criação de conteúdo educativo, ao apoio à análise de resultados e à análise de mercado:

| Categoria                                   | Exemplos de uso                                                                                                                                                                                                                                                                                      |
| ------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Criação e enriquecimento de conteúdo**    | Geração de questionários de conscientização, módulos de treinamento, comunicados e templates de simulação com base em tópicos específicos ou em materiais de referência (como páginas públicas, arquivos PDF e DOCX).                                                                                |
| **Políticas de segurança e documentos**     | Elaboração, revisão e adaptação de políticas internas de segurança da informação, glossários e diretrizes a partir de documentos da organização (PDF, DOCX ou imagens de achados via OCR) e modelos de layout do cliente, com revisão humana integral antes da adoção.                               |
| **Cartilhas e guias educativos ilustrados** | Criação de cartilhas estruturadas de conscientização a partir de tópicos ou materiais de referência, com ajuste de tom, extensão, layout e ilustrações opcionais.                                                                                                                                    |
| **Planejamento de campanhas e temas**       | Sugestão de campanhas, temas e cronogramas para o _roadmap_ do programa de conscientização, sujeita à validação de um administrador.                                                                                                                                                                 |
| **Planejamento de simulações direcionadas** | Sugestão de cenários de simulação para áreas e perfis genéricos, predefinidos pela plataforma e comuns a qualquer organização (como Financeiro, RH e TI), sem uso de dados pessoais ou de perfis individuais, sujeita à validação de um administrador.                                               |
| **Análise executiva de resultados**         | Leitura analítica de indicadores agregados do programa (como envios, aberturas, cliques e reportes), sem dados pessoais, e sugestão de plano de ação com metas para o próximo ciclo no Relatório Executivo.                                                                                          |
| **Análise de mercado**                      | Pesquisa e análise de informações públicas sobre empresas e mercados (como sites e notícias), com fontes citadas e sem dados dos ambientes das organizações clientes.                                                                                                                                |
| **Geração de imagens**                      | Criação de ilustrações, ativos visuais e poses de mascote para vídeos educativos, cartilhas, treinamentos e templates, a partir de descrições escritas ou escolhidas pelos administradores da organização, com verificação automatizada para evitar marcas de terceiros, logotipos ou pessoas reais. |
| **Geração e atualização de vídeos**         | Produção de vídeos educativos em _motion graphics_, versões adaptadas para redes sociais (`9:16`, `4:5`, `1:1`) e recriação/atualização de vídeos existentes a partir de roteiros, _storyboards_ e conteúdos revisados pela organização, renderizados na infraestrutura isolada da PhishX.           |
| **Animações 3D educativas**                 | Geração de animações 3D interativas e renderizadas a partir de documentos corporativos ou temas de conscientização, com revisão de cenas e roteiros pela organização antes da publicação.                                                                                                            |
| **Narração de vídeos**                      | Geração de locução com voz sintética para vídeos e animações educativas, a partir de roteiros revisados pela organização.                                                                                                                                                                            |
| **Transcrição de áudio e vídeo**            | Conversão da fala de vídeos e áudios de treinamento em texto.                                                                                                                                                                                                                                        |
| **Legendagem**                              | Geração e sincronização automática de legendas, inclusive em outros idiomas.                                                                                                                                                                                                                         |
| **Tradução e localização**                  | Tradução de módulos de treinamento e localização de mensagens em múltiplos idiomas.                                                                                                                                                                                                                  |
| **Otimização textual**                      | Correção ortográfica, sumarização de textos e sugestões de temas.                                                                                                                                                                                                                                    |

### Usos não permitidos

Os recursos de IA da plataforma **não** são utilizados para:

- Tomar decisões exclusivamente automatizadas que produzam efeitos jurídicos ou afetem de forma significativa os interesses de pessoas, como contratação, desligamento, sanção disciplinar ou avaliação de desempenho.
- Criar perfis individuais de colaboradores ou direcionar simulações a pessoas específicas com base em análise de IA.
- Gerar conteúdo de simulação para uso fora de programas de conscientização autorizados pela organização cliente.
- Treinar ou ajustar modelos de IA com dados das organizações clientes.
- Oferecer assistentes de chat aberto de uso geral.
- Gerar imagens, vídeo ou áudio que reproduzam a imagem ou a voz de pessoas reais sem a devida autorização.

## 9. Supervisão Humana e Limitações

- **Supervisão humana:** A automação não ocorre de forma autônoma e irrestrita. A IA apresenta sugestões e conteúdos, e um usuário autorizado revisa, valida e toma a decisão final. Por exemplo, ao planejar um programa com campanhas e temas, a IA propõe opções e um administrador aprova, ajusta ou descarta a proposta. Sugestões exibidas em relatórios executivos, como análises, _roadmaps_ e cenários de simulação, têm caráter de recomendação: nenhuma campanha ou simulação é criada, agendada ou enviada sem a ação de um usuário autorizado. A geração da sugestão e a decisão do usuário ficam registradas para auditoria.

- **Revisão antes da publicação:** Conteúdos gerados por IA (textos, políticas, cartilhas, questionários, traduções, legendas, transcrições, narrações, imagens, vídeos, animações 3D, análises e recomendações) podem conter imprecisões e devem ser revisados pela organização antes de serem disponibilizados a colaboradores, à alta gestão ou a terceiros.

- **Identificação de conteúdo gerado por IA:** Conteúdos gerados por IA são identificados como tal na plataforma e nos relatórios executivos exportados, para que qualquer destinatário conheça a sua origem.

- **Apoio à decisão:** Análises, metas e planos de ação sugeridos pela IA servem de apoio à decisão e não substituem a avaliação da organização.

- **Adequação de temas e cenários:** Cabe à organização cliente avaliar se os temas e os cenários de simulação sugeridos são adequados à sua cultura e às suas políticas internas antes de utilizá-los.

- **Direitos dos titulares:** Solicitações de titulares de dados relacionadas ao uso de IA são atendidas pelos canais indicados na [seção 12](#_12-contato-e-governanca-de-privacidade), em conformidade com a legislação aplicável.

## 10. Auditoria e Rastreabilidade

Todas as atividades de IA na plataforma possuem registro auditável. Os registros cobrem as interações dos usuários, as operações executadas e a rastreabilidade das decisões, incluindo:

| Categoria                                | O que é registrado                                                                                                                                                                                       |
| ---------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Identidade, acesso e contexto**        | Quem executou a ação, quais atividades e ações foram realizadas, data e hora, acessos e consultas a dados corporativos e eventos administrativos.                                                        |
| **Prompts, respostas e replicabilidade** | _Prompts_ completos, contextos utilizados, respostas geradas e parâmetros necessários para replicar as consultas e auditar como os resultados e as sugestões foram construídos.                          |
| **Decisão humana**                       | A sugestão apresentada pela IA e a validação ou decisão final tomada pelo usuário autorizado.                                                                                                            |
| **Telemetria e governança do modelo**    | Modelo utilizado (ou perfil de máquina GPU e região, em execuções de renderização de vídeo), nível de esforço ou raciocínio configurado, consumo de _tokens_, tempo de execução e custo estimado em US$. |

**Integridade e acesso aos registros:**

- Os registros são imutáveis e protegidos por selo criptográfico _hash_ SHA-256 (`record-sha256`), o que permite verificar sua integridade.
- Os registros ficam disponíveis para consulta na plataforma, para exportação em relatórios e para acesso via API. Consulte [Auditoria](../guide/companies/audit.md) e [Tipos de Relatórios](../guide/results/reports/types.md).
- As informações registradas permitem reproduzir execuções, analisar o comportamento dos modelos e rastrear decisões de ponta a ponta.
- O acesso aos registros é restrito a usuários autorizados da organização cliente, conforme os perfis e as permissões configurados na plataforma.
- Os registros são mantidos durante toda a vigência da assinatura e do contrato da organização cliente com a plataforma PhishX. A cada renovação, o prazo de retenção é estendido pelo novo período contratado.
- O ciclo de vida da informação acompanha o contrato. Após o encerramento sem renovação, todos os dados do ambiente (_tenant_) da organização cliente, incluindo os registros de auditoria, os dados online, os _backups_ e os demais ativos, são removidos por completo, em conformidade com as boas práticas de descarte seguro de dados.

## 11. Gestão de Mudanças e Transparência

A PhishX mantém um processo contínuo de gestão de mudanças e de comunicação sobre suas capacidades de IA:

- **Notificações antecipadas:** Atualizações que introduzam novos recursos ou alterem as capacidades de IA são comunicadas com antecedência por meio de notas de lançamento (_release notes_) e comunicados oficiais.

- **Mudanças de provedores:** A inclusão ou a substituição de provedores de IA é refletida nesta política e comunicada pelos mesmos canais.

- **Avaliação de riscos:** Qualquer alteração estrutural ou de integração que envolva IA passa por avaliação prévia de impacto à privacidade e à segurança.

- **Revisão da política:** Esta política é revisada periodicamente e sempre que houver mudança relevante nos recursos de IA, nos provedores ou na legislação aplicável.

## 12. Contato e Governança de Privacidade

Para dúvidas, solicitações ou informações adicionais sobre a governança de IA e a privacidade de dados na PhishX, entre em contato com nosso Encarregado pelo Tratamento de Dados Pessoais (DPO) pelos canais oficiais de suporte da plataforma ou pelo e-mail [support@phishx.io](mailto:support@phishx.io).
