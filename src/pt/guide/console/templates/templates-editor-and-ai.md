---
title: "Criar e editar modelos com o Assistente de IA"
tags:
  - Modelos
  - Criar Modelo
  - Assistente de IA
  - Localizar Modelo
  - Editor
---

# Criar e editar modelos com o Assistente de IA

> Crie e edite modelos no editor visual ou HTML e use o Assistente de IA para redigir, revisar e localizar (traduzir e adaptar) modelos.

## O que esta página faz

O **Editor de Modelos** permite criar ou personalizar mensagens, treinamentos e páginas da sua empresa com controle completo de metadados, variáveis dinâmicas, imagens geradas por IA e um **Assistente de IA integrado** para redação e localização cultural.

## Vídeo: ação principal passo a passo

::: tip Passo a passo em vídeo: Criar um modelo do zero ou a partir de um modelo base
O vídeo passo a passo final desta tela será publicado na Fase 7 (até 15/01/2027).
:::

## Tarefa principal: Criar um modelo do zero ou a partir de um modelo base

1. Preencha o **Nome** único do modelo e defina **Acesso**, **Idioma**, **Tipo** e **Objetivo** (Simulação ou Comunicação).
2. Opcionalmente, selecione um **Layout** ou **Modelo base** para acelerar a criação e adicione **Etiquetas**.
3. Construa o texto e os componentes no **Editor Visual** (ou alterne para o editor HTML quando necessário).
4. Clique em **Testar** para validar o visual final e clique em **Enviar / Salvar** para confirmar.

## Tarefas secundárias

### Usar o Assistente de IA para localizar (traduzir e adaptar) o modelo

Clique em **Localizar** na barra do Assistente de IA do editor, escolha o idioma e o contexto cultural de destino (ex.: PT-BR para ES-LATAM ou EN-US), revise o texto adaptado preservando variáveis (`{{name}}`, links) e aplique diretamente ao editor.


### Usar o Assistente de IA para redigir, resumir ou revisar o modelo

Clique em **Redigir com IA**, descreva o tema da campanha ou peça revisão ortográfica, título ou resumo. Você pode refinar em múltiplas interações e voltar a prompts anteriores no histórico.


### Gerar e inserir imagens com IA direto no editor

Abra o painel de **Imagens com IA** dentro do editor para gerar uma ilustração sob medida ou reutilizar uma imagem do hub [Imagens (IA)](/pt/guide/console/aifeatures/ai-images) com um clique.


### Começar por um padrão ou inserir linhas comuns

Um modelo de e-mail vazio, de comunicação ou de simulação, e uma página vazia de simulação web abrem no **Editor Visual** com **Comece por um padrão**: os formatos mais usados em cada tipo (em uma página, com o formulário de acesso), cada um com uma pequena imagem. Escolha um, ou **Começar em branco**; o botão **Padrões** da barra do editor mostra a lista de novo e pergunta antes de substituir um modelo que já tem conteúdo. Na aba **Rows**, **Comuns** traz linhas prontas (cabeçalho, conteúdo, rodapé) para inserir ou arrastar. As imagens de exemplo de um padrão ou de um bloco novo são quadros cinza: troque-as antes de salvar, ou o editor pergunta primeiro.

### Criar uma imagem com IA a partir de um bloco de imagem

No **Editor Visual**, selecione um bloco de imagem e clique em **Criar com IA**, abaixo de **Browse / Upload Image**. O pedido **Imagem** abre para esse bloco: escolha **Do modelo** (o texto do modelo conta o que a imagem deve mostrar; você pode acrescentar algumas palavras) ou **De um prompt** (você descreve a imagem) e clique em **Gerar rascunho**. **Usar esta** coloca a imagem no bloco que pediu, mesmo que você tenha selecionado outro enquanto ela era feita. O botão só aparece onde imagens com IA são permitidas (nunca em um e-mail de simulação, uma simulação web ou um redirecionamento), e o modelo precisa estar salvo.


### Ditar parágrafos por voz diretamente no editor

Clique em **Ditar por voz** (ícone de microfone) na barra do Editor Visual ou HTML, fale por até 2 minutos e clique em **Parar e transcrever**. Revise ou edite o texto antes de aplicar, alterne entre **Parágrafos IA** e **Transcrição original** (variáveis como `%nome%` ou `{{name}}` são preservadas) e clique em **Inserir no cursor**. Um único passo de **Desfazer** remove os parágrafos inseridos, e o áudio é descartado imediatamente após a transcrição.


### Clonar, adquirir, publicar ou criar rascunho a partir de E-mails relatados

Ao abrir a tela em modo **Clonar** ou **Adquirir**, todos os campos vêm preenchidos com base no modelo original para edição segura sem sobrescrever o item de origem. Também é possível iniciar um rascunho HTML de simulação higienizado (com todos os links convertidos em `%link%`) diretamente de um caso em [E-mails relatados](/pt/guide/console/results/results-triage), mesmo com a IA desativada.

### Proteção de comandos no Assistente de IA

Pedidos abertos que tentam alterar instruções do sistema são recusados no console e no servidor, e toda resposta do Assistente de IA é exibida estritamente como texto (nunca como tags HTML executáveis).


## Dicas e boas práticas

::: tip Dica
O Assistente de IA respeita a chave de IA da empresa (`Configurações › Perfil da Empresa`) e registra cada uso em Auditoria de IA.
:::

## Veja também

- [Modelos da Empresa](/pt/guide/console/templates/templates-account-index)
- [Wizard de Criação de Modelos](/pt/guide/console/templates/templates-wizards)
- [Hub de Imagens com IA](/pt/guide/console/aifeatures/ai-images)
- [E-mails relatados](/pt/guide/console/results/results-triage)
- [Campanhas (Criar e Gerenciar)](/pt/guide/console/campaigns/campaigns-campaigns)
