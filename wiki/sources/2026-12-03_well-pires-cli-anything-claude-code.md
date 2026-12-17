---
title: "CLI Anything: conectar qualquer aplicativo ao Claude Code por linha de comando"
type: source
source_file: "2026-12-03_well_pires_DgfgtUlxEAE.md"
author: "@Well Pires"
date: 2026-12-03
format: reel
tags: [claude-code, claude, tokens, automação, otimização, ferramentas-ia]
source_url: "https://www.instagram.com/reel/DgfgtUlxEAE/"
source_count: 1
---

# CLI Anything: conectar qualquer aplicativo ao Claude Code por linha de comando

> **Fonte:** [[2026-12-03_well_pires_DgfgtUlxEAE]] | **Autor:** @Well Pires | **Data:** 2026-12-03 | **Formato:** reel | **[↗ Ver post](https://www.instagram.com/reel/DgfgtUlxEAE/)**

## TL;DR
O repositório gratuito CLI Anything faz o Claude Code gerar uma interface de linha de comando para qualquer aplicativo, inclusive os que não têm conector, e o autor afirma que isso gasta menos tokens que MCP.

## Contexto
Reel de um criador brasileiro com o gancho "Claude resolveu seu maior problema". Apesar do gancho, a solução apresentada é um repositório de terceiros no GitHub, não um lançamento da Anthropic. A transcrição escreve "Cloud" e "Cloud Code".

## O que foi ensinado
- **Problema:** quem automatiza tarefas como emissão de notas fiscais ou processamento de pagamentos trava quando o aplicativo não está na lista de conectores do Claude.
- **Solução:** instalar o repositório CLI Anything, rodar `/cli-anything` no Claude Code e informar o aplicativo a automatizar.
- **O que acontece:** o Claude gera uma linha de comando para acessar o aplicativo, seja ele instalado no computador ou aberto e logado no navegador. Exemplos citados: NotebookLM, Notion e [[obsidian]].
- **Argumento de eficiência:** com MCP, todas as definições de ferramentas são carregadas no contexto de uma vez, o que consome tokens e tempo de raciocínio para escolher o comando. Com CLI, o agente só chama o comando de que precisa.

## Insights para o wiki
- Confirma a seção "API endpoints vs MCP servers" de [[otimização-de-tokens]]: integrações carregadas sob demanda custam menos contexto que servidores MCP sempre ativos.
- Novidade: a CLI é **gerada pelo próprio agente** para um app que não oferece API nem conector.
- Não verificado: a afirmação de que é "melhor e mais rápido que os conectores" é do autor, sem medição. O reel não mostra o repositório nem o link (enviado por comentário).
- Atenção de segurança: uma CLI que opera aplicativos logados age com as permissões da sua sessão. Emissão de nota fiscal e pagamentos pedem revisão humana antes de executar, na linha de [[segurança-com-ia]].

## Entidades relacionadas
- [[well-pires]] — autor do reel
- [[cli-anything]] — repositório apresentado
- [[claude-code]] — ambiente onde o comando roda
- [[obsidian]] — um dos aplicativos citados como exemplo

## Conceitos relacionados
- [[otimização-de-tokens]] — CLI sob demanda vs MCP carregado inteiro no contexto
