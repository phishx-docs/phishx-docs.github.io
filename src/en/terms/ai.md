---
lastUpdated: false
---

# AI Policy

::: tip Summary

- The use of AI on the platform is **optional** and can be fully disabled in each environment.
- Customer organizations' data is **not used to train** AI **models**.
- AI **suggests**; authorized people **review and decide**.
- Every AI activity has an **auditable record**, available for review and export.

:::

## 1. Overview and Commitment

PhishX adopts a **Security & Privacy by Design** approach to developing and delivering Generative Artificial Intelligence (Generative AI) features in its SaaS platform.

This policy sets out the guidelines for governance, data protection, usage limitations, auditing, and transparency regarding how AI is used on the platform, in order to preserve the confidentiality and integrity of customer organizations' data.

These guidelines take as reference the Brazilian General Data Protection Law (LGPD, Law No. 13,709/2018), the General Data Protection Regulation (GDPR), the ISO/IEC 42001 standard, the _NIST AI Risk Management Framework_, and the _OWASP Top 10 for LLM Applications_.

## 2. Scope and Roles

This policy applies to all PhishX platform features that use Generative AI models, across all customer organization environments (_tenants_).

In the processing of personal data carried out by these features:

- **Customer organization:** acts as the data **controller** and decides whether AI features will be used in its environment.
- **PhishX:** acts as the **processor**, processing data according to the customer organization's instructions and the contract in force.
- **AI providers:** act as **sub-processors**, processing data exclusively to execute the requests sent by PhishX.

## 3. AI Providers and Models

PhishX integrates, through secure APIs, with global AI providers that maintain independent security certifications (such as SOC 2 Type II and ISO/IEC 27001) and commercial data protection terms:

| Provider                             | Models and services                                                                  | Purpose on the platform                                                                                                                                                                                                                                                                                                                                                             | Provider data commitments                                                                                                                                                                           |
| ------------------------------------ | ------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **OpenAI**                           | GPT family models (for example, GPT-6) and speech models (such as Whisper)           | Text generation, analysis, and translation; creation and review of policies, awareness primers, communications, training modules, and video/animation scripts; planning of campaigns, themes, and targeted simulations; executive analysis of results; audio transcription                                                                                                          | [Enterprise privacy](https://openai.com/enterprise-privacy/)                                                                                                                                        |
| **Microsoft (Azure OpenAI Service)** | Models hosted in the Azure enterprise environment                                    | Text generation, analysis, and translation                                                                                                                                                                                                                                                                                                                                          | [Data, privacy, and security](https://learn.microsoft.com/legal/cognitive-services/openai/data-privacy)                                                                                             |
| **Anthropic**                        | Claude family models                                                                 | Text generation, analysis, and translation; creation, review, and adaptation of policies, awareness primers, communications, training modules, and video/animation scripts; automated visual quality checks; planning of campaigns, themes, and targeted simulations; executive analysis of results; market analysis based on public information, with web search and cited sources | [Commercial terms](https://www.anthropic.com/legal/commercial-terms) and [trust center](https://trust.anthropic.com/)                                                                               |
| **Google (Vertex AI)**               | Gemini image generation models (Nano Banana family)                                  | Generation of illustrations, mascot poses, and visual assets for educational videos, awareness primers, training content, and templates                                                                                                                                                                                                                                             | [Generative AI data governance](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/data-governance) and [data processing addendum](https://cloud.google.com/terms/data-processing-addendum) |
| **ElevenLabs**                       | Speech synthesis (_text-to-speech_) and speech recognition (_speech-to-text_) models | Video and animation narration; audio and video transcription; subtitle generation                                                                                                                                                                                                                                                                                                   | [Data processing addendum](https://elevenlabs.io/dpa) and [compliance center](https://compliance.elevenlabs.io/)                                                                                    |
| **Higgsfield**                       | Image and video generation models available on its platform                          | Image generation for training content and templates; video generation                                                                                                                                                                                                                                                                                                               | [Terms of service](https://higgsfield.ai/terms) and [privacy policy](https://higgsfield.ai/privacy)                                                                                                 |

The use cases served by these providers are described in [section 8](#_8-authorized-ai-use-cases).

In addition to the AI providers above, the rendering of educational videos, motion graphics, and 3D animations is carried out on PhishX's own infrastructure using ephemeral, isolated GPU virtual machines on Google Cloud (United States — `us-central1` — and Brazil — `southamerica-east1`), with no external internet access, no persistent storage on the VM, and automatic deletion after each batch finishes (see [section 5, item 7](#_5-data-protection-and-non-training-guarantees)).

The model used in each feature is defined by PhishX based on security, quality, and performance criteria, and is recorded in the audit trail of each execution (see [section 10](#_10-audit-and-traceability)).

## 4. Compliance with Third-Party API Policies

### Google Limited Use Requirements

In compliance with the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements, PhishX publicly states:

> **Data Compliance Statement:**
> _"The use and transfer of raw or derived user data received from Google Workspace APIs will adhere to the Google API Services User Data Policy, including the Limited Use requirements."_

Data obtained through Google Workspace APIs is **not used to develop, improve, or train generalized AI or machine learning models**, and the guarantees in [section 5](#_5-data-protection-and-non-training-guarantees) apply to it in full.

## 5. Data Protection and Non-Training Guarantees

PhishX applies the following guarantees to all data processed by AI features:

1. **No model training:** No raw data, institutional context, personal data, campaign or simulation result, or metadata originating from customer organizations is used to train, retrain, or fine-tune AI models, whether they belong to PhishX or to third parties (OpenAI, Microsoft, Anthropic, Google, ElevenLabs, Higgsfield, or others).

2. **Isolation between customers:** Data sent in an AI request is used exclusively to respond to the request of the organization that originated it, and is never shared with or accessible to other customers. The market comparisons (_benchmarking_) displayed on the platform use only aggregated and anonymized statistical averages, which do not allow organizations or individuals to be identified.

3. **Data minimization:** Each feature sends the provider only the information needed to perform the requested task. Analysis and planning features use aggregated indicators, with no personal data. Even though they do not identify individuals, these indicators are treated as confidential information of the customer organization and receive all the guarantees in this section.

4. **Encryption:** All API calls to AI providers are encrypted in transit (TLS).

5. **Retention by providers:** Providers process data only to execute the request. Where retention occurs, it is temporary, limited to the period set out in each provider's commercial terms, and intended exclusively for security and abuse prevention purposes, with no use for model training.

6. **Records at PhishX:** The prompts, responses, and metadata of each execution are stored in the audit trail of the customer organization's environment (see [section 10](#_10-audit-and-traceability)), with the same isolation, access control, and protection applied to the rest of the platform's data.

7. **International transfer:** Processing by AI providers may take place outside the country where the data originated. Likewise, PhishX's own processing for rendering educational videos, motion graphics, and 3D animations may run on ephemeral, isolated GPU virtual machines operated by PhishX on Google Cloud in the United States (`us-central1`) or in Brazil (`southamerica-east1`), accessing only the respective organization's files through short-lived signed URLs, over a private network with no external internet access, and with automatic deletion of the VM upon completion or timeout. In all such cases, the international transfer is covered by the contractual safeguards provided for in the applicable legislation (LGPD and GDPR).

## 6. Prompt Architecture and Risk Mitigation

To protect the platform and its users against known threats in AI solutions, such as prompt injection, jailbreak, data exfiltration, and data poisoning, PhishX implements:

- **Closed and controlled prompts:** The platform does not offer open chat interfaces to end users or administrators. System prompts are predefined in the backend and restricted to the operational scope of each feature.

- **External content treated as data:** Text entered by the user and reference materials (such as public pages, PDF and DOCX files, and reference images) are treated as data to be processed, not as instructions to the model.

- **Input and output validation:** Submitted content and generated responses are validated and sanitized so that only the necessary content is returned, preventing the leakage of system prompts and the undue exposure of data.

- **Least privilege:** AI features do not perform administrative actions autonomously. Any action that affects the environment depends on confirmation by an authorized user (see [section 9](#_9-human-oversight-and-limitations)).

- **Secure credential management:** The API keys for AI providers are stored in encrypted secret vaults within PhishX infrastructure, under Role-Based Access Control (RBAC), and are never exposed to the client or the browser.

- **No training on customer data:** Since customer organizations' data is not used to train models, there is no training data poisoning vector arising from the use of the platform.

## 7. Customer Control and Optional Use

- **Optional activation:** The use of any Generative AI functionality on the PhishX platform is **entirely optional**.

- **Global deactivation:** Customer organizations have the autonomy to disable all AI features in their environment (_tenant_) through the platform's governance settings. With the features disabled, no data from the environment is sent to AI providers, and executive reports are generated without the AI-produced sections.

- **Access control:** The use of AI features respects the roles and permissions configured by the customer organization on the platform.

## 8. Authorized AI Use Cases

Generative AI at PhishX is restricted to workflow optimization, the creation of educational content, support for the analysis of results, and market analysis:

| Category                            | Examples of use                                                                                                                                                                                                                                                                           |
| ----------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Content creation and enrichment** | Generation of awareness quizzes, training modules, communications, and simulation templates based on specific topics or reference materials (such as public pages, PDF, and DOCX files).                                                                                                  |
| **Security policies and documents** | Drafting, reviewing, and adapting internal information security policies, glossaries, and guidelines from organizational reference documents (PDF, DOCX, or finding images via OCR) and customer layout templates, with full human review before adoption.                                |
| **Illustrated awareness primers**   | Creation of structured cybersecurity awareness primers and guides from topics or reference materials, with customizable tone, length, layout, and optional illustrations.                                                                                                                 |
| **Campaign and theme planning**     | Suggestion of campaigns, themes, and schedules for the awareness program roadmap, subject to validation by an administrator.                                                                                                                                                              |
| **Targeted simulation planning**    | Suggestion of simulation scenarios for generic areas and profiles, predefined by the platform and common to any organization (such as Finance, HR, and IT), without the use of personal data or individual profiles, subject to validation by an administrator.                           |
| **Executive analysis of results**   | Analytical reading of aggregated program indicators (such as sends, opens, clicks, and phishing reports), with no personal data, and suggestion of an action plan with targets for the next cycle in the Executive Report.                                                                |
| **Market analysis**                 | Research and analysis of public information about companies and markets (such as websites and news), with cited sources and without data from customer organizations' environments.                                                                                                       |
| **Image generation**                | Creation of illustrations, visual assets, and mascot poses for educational videos, awareness primers, training content, and templates from descriptions written or chosen by the organization's administrators, with automated checks to avoid third-party brands, logos, or real people. |
| **Video generation and remake**     | Production of motion-graphic educational videos, social-format adaptations (`9:16`, `4:5`, `1:1`), and remakes/updates of existing training videos from scripts, storyboards, and content reviewed by the organization, rendered on PhishX's isolated GPU infrastructure.                 |
| **Educational 3D animations**       | Generation of interactive and rendered 3D animations from corporate documents or awareness topics, with scene and script review by the organization before publication.                                                                                                                   |
| **Video narration**                 | Generation of synthetic voice-over for educational videos and animations, from scripts reviewed by the organization.                                                                                                                                                                      |
| **Audio and video transcription**   | Conversion of speech in training videos and audio into text.                                                                                                                                                                                                                              |
| **Subtitling**                      | Automatic generation and synchronization of subtitles, including in other languages.                                                                                                                                                                                                      |
| **Translation and localization**    | Translation of training modules and localization of messages into multiple languages.                                                                                                                                                                                                     |
| **Text optimization**               | Spell-checking, text summarization, and theme suggestions.                                                                                                                                                                                                                                |

### Non-permitted uses

The platform's AI features are **not** used to:

- Make solely automated decisions that produce legal effects or significantly affect people's interests, such as hiring, termination, disciplinary action, or performance evaluation.
- Create individual profiles of employees or target simulations at specific people based on AI analysis.
- Generate simulation content for use outside awareness programs authorized by the customer organization.
- Train or fine-tune AI models with customer organizations' data.
- Offer general-purpose open chat assistants.
- Generate images, video, or audio that reproduce the image or voice of real people without proper authorization.

## 9. Human Oversight and Limitations

- **Human oversight:** Automation does not occur in an autonomous and unrestricted manner. AI presents suggestions and content, and an authorized user reviews, validates, and makes the final decision. For example, when planning a program with campaigns and themes, AI proposes options and an administrator approves, adjusts, or discards the proposal. Suggestions displayed in executive reports, such as analyses, roadmaps, and simulation scenarios, are recommendations: no campaign or simulation is created, scheduled, or sent without the action of an authorized user. The generation of the suggestion and the user's decision are recorded for auditing.

- **Review before publication:** AI-generated content (text, policies, awareness primers, quizzes, translations, subtitles, transcriptions, narrations, images, videos, 3D animations, analyses, and recommendations) may contain inaccuracies and must be reviewed by the organization before being made available to employees, senior management, or third parties.

- **Identification of AI-generated content:** AI-generated content is identified as such on the platform and in exported executive reports, so that any recipient knows its origin.

- **Decision support:** Analyses, targets, and action plans suggested by AI serve as decision support and do not replace the organization's own assessment.

- **Suitability of themes and scenarios:** It is up to the customer organization to assess whether the suggested themes and simulation scenarios are suitable for its culture and internal policies before using them.

- **Data subject rights:** Requests from data subjects related to the use of AI are handled through the channels indicated in [section 12](#_12-contact-and-privacy-governance), in accordance with the applicable legislation.

## 10. Audit and Traceability

All AI activities on the platform have an auditable record. The records cover user interactions, the operations performed, and the traceability of decisions, including:

| Category                                  | What is recorded                                                                                                                                                                    |
| ----------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Identity, access, and context**         | Who performed the action, which activities and actions were carried out, date and time, access to and queries of corporate data, and administrative events.                         |
| **Prompts, responses, and replicability** | Complete prompts, the contexts used, the responses generated, and the parameters needed to replicate the queries and audit how the results and suggestions were built.              |
| **Human decision**                        | The suggestion presented by AI and the validation or final decision made by the authorized user.                                                                                    |
| **Model telemetry and governance**        | Model used (or GPU machine profile and region, for video rendering executions), configured effort or reasoning level, token consumption, execution time, and estimated cost in US$. |

**Integrity of and access to records:**

- Records are immutable and protected by a cryptographic SHA-256 hash seal (`record-sha256`), which allows their integrity to be verified.
- Records are available for review on the platform, for export in reports, and for access via API. See [Audit](../guide/companies/audit.md) and [Report Types](../guide/results/reports/types.md).
- The recorded information makes it possible to reproduce executions, analyze model behavior, and trace decisions end to end.
- Access to records is restricted to authorized users of the customer organization, according to the roles and permissions configured on the platform.
- Records are kept for the entire term of the customer organization's subscription and contract with the PhishX platform. With each renewal, the retention period is extended for the newly contracted term.
- The information lifecycle follows the contract. After termination without renewal, all data in the customer organization's environment (_tenant_), including audit records, online data, backups, and other assets, is completely removed, in accordance with good practices for secure data disposal.

## 11. Change Management and Transparency

PhishX maintains a continuous process for change management and for communication about its AI capabilities:

- **Advance notifications:** Updates that introduce new features or change AI capabilities are communicated in advance through release notes and official announcements.

- **Provider changes:** The addition or replacement of AI providers is reflected in this policy and communicated through the same channels.

- **Risk assessment:** Any structural or integration change involving AI undergoes a prior privacy and security impact assessment.

- **Policy review:** This policy is reviewed periodically and whenever there is a relevant change in AI features, providers, or applicable legislation.

## 12. Contact and Privacy Governance

For questions, requests, or further information about AI governance and data privacy at PhishX, please contact our Data Protection Officer (DPO) through the official platform support channels or by email at [support@phishx.io](mailto:support@phishx.io).
