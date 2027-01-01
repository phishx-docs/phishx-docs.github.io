---
title: "Create & edit templates with the AI Assistant"
tags:
  - Templates
  - Create Template
  - AI Assistant
  - Localize Template
  - Editor
---

# Create & edit templates with the AI Assistant

> Author templates in the visual or HTML editor and use the built-in AI Assistant to draft, polish, and localize templates across languages.

## What this page does

The **Template Editor** lets you create and customize email messages, trainings, and landing pages with dynamic variables, AI image insertion, and an **integrated AI Assistant** for writing and cultural localization.

## Video: primary task step by step

::: tip Step-by-step walkthrough: Create a template from scratch or a base layout
The final step-by-step walkthrough video for this screen will be published in Phase 7 (by Jan 15, 2027).
:::

## Primary task: Create a template from scratch or a base layout

1. Set a unique **Name** and choose **Access**, **Language**, **Type**, and **Objective** (Simulation or Communication).
2. Optionally pick a **Base layout** or **Base template** and add **Tags** for organization.
3. Author text and blocks in the **Visual Editor** (or switch to HTML mode when needed).
4. Preview/test your template and click **Submit / Save** to confirm.

## Secondary tasks

### Use the AI Assistant to localize (translate & adapt) the template

Click **Localize** in the editor's AI Assistant bar, choose the target language and regional tone, review the adapted copy (keeping variables like `{{name}}` intact), and apply it directly to the editor.


### Use the AI Assistant to write, summarize, or spell-check

Click **Write with AI**, describe the campaign scenario or request a title/summary/spell check, and iterate cleanly using prompt history.


### Generate and insert AI images inside the editor

Open the in-editor **AI Images** picker to create or reuse brand-aligned visuals from [AI Images](/en/guide/console/aifeatures/ai-images).


### Start from a pattern or add common rows

An empty e-mail template of a communication or a simulation, and an empty web simulation page, open in the **Visual Editor** with **Start from a pattern**: the formats most used in each kind (on a page, with its sign-in form), each with a small picture. Pick one, or **Start blank**; the **Patterns** button of the editor's top bar shows the list again and asks before it replaces a template that has content. In the **Rows** tab, **Common** holds ready rows (header, content, footer) to insert or drag. The example pictures of a pattern or of a new block are grey frames: replace them before saving, or the editor asks first.

### Create an AI image from an image block

In the **Visual Editor**, select an image block and click **Create with AI**, under **Browse / Upload Image**. The **Image** request opens for that block: choose **The template** (its text tells what the image should show; you can add a few words) or **A prompt** (you describe the image) and click **Generate draft**. **Use this one** puts the image into the block that asked, even if you selected another one while it was made. The button appears only where AI images are allowed (never on a simulation e-mail, a web simulation or a redirection), and the template must be saved first.


### Dictate paragraphs by voice directly into the editor

Click **Dictate with voice** (microphone icon) in the Visual or HTML editor toolbar, speak for up to 2 minutes, and click **Stop & transcribe**. Review or edit the transcribed text, switch between **AI paragraphs** and **Original transcript** (variables such as `%name%` or `{{name}}` stay preserved), and click **Insert at cursor**. One **Undo** step removes the inserted paragraphs cleanly, and audio is discarded immediately after transcription.


### Clone, acquire, publish, or draft from Reported E-mails

Cloning or acquiring pre-fills the editor safely without modifying the original template. You can also launch a sanitized HTML simulation draft (with all links rewritten to `%link%`) directly from a case in [Reported E-mails](/en/guide/console/results/results-triage), even when AI is turned off.

### AI prompt safety guardrails

Open commands attempting to override system prompts are refused in both the console and backend, and every AI response renders strictly as plain text—never raw executable tags.


## Tips and best practices

::: tip Tip
The AI Assistant is governed by your company's AI switch and logs usage in AI Activity.
:::

## See also

- [Company Templates](/en/guide/console/templates/templates-account-index)
- [Template Creation Wizard](/en/guide/console/templates/templates-wizards)
- [AI Images Hub](/en/guide/console/aifeatures/ai-images)
- [Reported E-mails](/en/guide/console/results/results-triage)
- [Campaigns (Create & Manage)](/en/guide/console/campaigns/campaigns-campaigns)
