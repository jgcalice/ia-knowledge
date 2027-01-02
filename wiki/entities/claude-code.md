---
title: "Claude / Claude Code"
type: entity
category: tool
tags: [llm, claude, anthropic, claude-code, ia, claude-managed-agents]
source_count: 62
last_updated: 2027-01-02
---

# Claude / Claude Code

> **Categoria:** Ferramenta — LLM | **Fabricante:** Anthropic | **Aparece em:** 5 fontes

## O que é

Claude é o modelo de linguagem da Anthropic. Claude Code (referido nos posts como "Cloud Code" ou "CloudCode") é a interface CLI/agente do Claude, capaz de executar código, integrar ferramentas via conectores e fazer scraping. Nas fontes deste wiki, é a ferramenta central em quase todos os workflows.

## Modelos mencionados

| Modelo | Características (conforme [[2026-04-18_7-hacks-tokens-claude]]) |
|--------|----------------------------------------------------------------|
| Haiku | Tarefas simples, classificação, formatação, alto volume |
| Sonnet | Código, análise de dados, Q&A geral — melhor custo-benefício |
| Opus | Arquitetura complexa, debugging profundo, escrita longa — ~5x mais caro que Sonnet |

## Usos documentados no wiki

- **Geração de leads via Google Maps** — com [[api-file]] ([[lucas-garcia-pit]]) e [[apify]] ([[hudson-brendon]])
- **Otimização de perfil LinkedIn** — via prompts estruturados ([[bruno-souza]])
- **Interpretação de documentos** — com pré-processamento via [[markitdown]] ([[rafael-brandao]])
- **Busca de emprego automatizada** — sistema Career Ops avalia 700+ vagas e gera currículos ATS ([[2026-04-07_career-ops-busca-emprego-ia]])
- **Redesenho de carreira** — prompts Tim Ferriss e Naval Ravikant para estratégia de riqueza ([[god-of-prompt]], [[simplifying-ai]])
- **Certificação Architect** — exame formal da Anthropic para AI Engineering ([[bashiri]])
- **Criação de marca completa** — 120+ agentes em pipeline para branding em 2h ([[rafael-brandao]])
- **SEO com IA** — criação de llms.txt e Markdown mirrors para ranking no Google ([[brycen-wood]])
- **Estratégia de negócios** — 7 prompts para análise de mercado, oferta e escalonamento ([[evolving-ai]], [[business-bulls]])
- **Monetização de skills** — prompts para identificar o que vender e plano de 20 dias ([[sabrina-ramonov]])
- **Memória infinita via grafo** — instalação do [[graphify]] mapeia o workspace em grafo de conhecimento → 71,5x menos tokens por sessão ([[marc-cleroux]])
- **Descoberta de skills** — `find-skills` (Vercel Labs): meta-skill instalada via `npx` que busca entre milhares de skills publicadas no GitHub usando linguagem natural ([[pablo-in-public]])
- **Prospecção via Conector** — uso dos Conectores do Claude.ai + [[vibe-prospecting]] para gerar listas de leads por nicho/cargo/cidade, 100% gratuito via browser ([[eduardo-santos]])
- **Produtividade diária sem CLI** — uso conversacional do Claude para emails, resumo de PDFs, tone setting e outros 20+ casos de uso sem instalação ([[yik-chan]])
- **Análise de dados automática** — cookbook oficial da Anthropic: upload CSV → Claude Managed Agents gera relatório HTML interativo com gráficos via `agent_toolset_20260401` ([[ai-updater]])
- **Candidaturas personalizadas** — análise de job descriptions + reescrita de currículo + geração de cover letter por vaga; caso documentado: 6 entrevistas em 7 dias ([[coding-ai-fullstack]])
- **Orquestração via Ruflo** — camada open-source `ruvnet/ruflo` adiciona 100+ agentes auto-organizáveis com roteamento automático de modelo por complexidade → -50% custo de tokens, +250% uso por sessão ([[duncan-rogoff]])

## Modos de operação

| Modo | Como ativar | Comportamento |
|------|-------------|---------------|
| Auto Mode | `Shift+Tab` 3x no CLI | Claude decide permissões autonomamente — permite sessões contínuas de horas sem interrupção. Recomendado como padrão. |
| Accept Edits | `Shift+Tab` 2x | Aceita edições automaticamente, mas ainda pede aprovação para ações maiores |
| Default | padrão | Pede aprovação a cada passo |

Documentado por [[alex-finn]] em [[2026-04-18_alex-finn-dicas-claude-code]].

## Níveis de esforço (/effort)

Configurado via `/effort` (Boris Cherny / [[alex-finn]]):

| Nível | Quando usar |
|-------|-------------|
| max | Prompt inicial de kickoff de app (frontload completo) |
| extra high | Maioria das tarefas de desenvolvimento |
| high / medium / low | Planos baratos ou tarefas triviais (ex: mudar cor de botão) |

## Adaptive Thinking (Opus 4.7)

Opus 4.7 **removeu o toggle de extended thinking** do Opus 4.6. O controle de profundidade de raciocínio agora é feito via prompt:
- Tarefa complexa: `"think carefully step by step"`
- Tarefa simples: `"prioritize responding quickly rather than thinking deeply"`

Os dois eixos de controle são independentes: `/effort` controla duração total na tarefa; instrução de thinking controla profundidade por microtarefa.

## /ultra review — revisão multi-agente em cloud

([[nate-herk]], [[2026-05-03_nate-herk-6-habilidades-claude-code]])

Lançado com Opus 4.7. Diferente do `/review` (local), o `/ultra review` sobe o branch para um sandbox na nuvem e spawna uma frota de agentes revisores em paralelo — cada um atacando o código de um ângulo diferente (lógica, segurança, performance, edge cases). Um bug só entra na lista se for **reproduzido e verificado independentemente** — sem falsos positivos, sem nitpicks de estilo.

| | `/review` | `/ultra review` |
|---|---|---|
| Onde roda | Local | Cloud sandbox |
| Agentes | 1 | Frota em paralelo |
| Verificação | Single pass | Reprodução independente exigida |
| Custo | Tokens normais | 3 runs grátis → $5–$20/run |
| Tempo | Segundos | 10–20 min (background) |
| Requisito | — | Conta Claude (não só API key) |

**Versão mínima**: Claude Code 2.1.86+ — não precisa instalar, já vem embutido.

**Fluxo recomendado**: planejar com Superpowers → executar com GSD → `/ultra review` antes de qualquer merge crítico (pagamentos, auth, migrações de banco).

## codex-plugin-cc — segunda opinião oficial da OpenAI (via [[neeraj-chemburkar]])

Plugin oficial lançado pela OpenAI que roda o Codex dentro do Claude Code, funcionando na camada gratuita do ChatGPT: `/codex:review` (segunda opinião sobre o diff), `/codex:adversarial-review` (ataca as suposições do código) e `/codex:rescue` (assume uma sessão travada). Alternativa cross-lab ao `/ultra review` nativo — primeiro caso documentado no wiki de uma lab concorrente construindo integração oficial dentro do Claude Code.

→ [[codex-plugin-cc]] · [[2026-08-26_neeraj-chemburkar-10-skills-claude]]

## Comandos built-in (pouco conhecidos)

Documentados por [[sal-shirgaleev]] em [[2026-04-22_sal-shirgaleev-5-comandos-claude]] e [[alex-finn]] em [[2026-04-18_alex-finn-dicas-claude-code]]:

| Comando | Função |
|---------|--------|
| `/init` | Escaneia o projeto e gera CLAUDE.md automaticamente com contexto, convenções e estrutura |
| `#` | Adiciona regra permanente ao rulebook pessoal em 3 segundos (ex: `# Never use var`) |
| `/review` | Auditoria completa do codebase: bugs, edge cases, segurança, code smell |
| `/plan` | Gera mapa de execução (etapas, arquivos, decisões) antes de escrever qualquer código |
| `/compact` | Comprime o histórico da sessão sem perder intenção — evita "esquecimento" em sessões longas |
| `/recap` | Gera resumo de uma linha de tudo que o agente fez na sessão — útil ao retomar sessões longas |
| `/effort` | Configura o nível de esforço por tarefa (low/medium/high/extra high/max) |
| `/re` (Rewind) | Pula para qualquer mensagem anterior e descarta tudo depois; inclui opção "summarize from here" para handoff |
| `/btw` | Overlay para perguntas rápidas que **não entram no histórico** da sessão — mantém contexto limpo |
| `/context` | Mostra o consumo atual de tokens na sessão em percentuais por fonte (system prompts, arquivos, MCP servers) |
| `/voice` | Comando nativo de voz (em rollout); permite ditar instruções direto no terminal |
| `/loop` | Executa um prompt em intervalo recorrente em background; alerta só quando precisa de input; dura até 3 dias |
| `/hooks` | Configura hooks de notificação (ex: som ao terminar sessão) em linguagem natural |

## Estrutura da pasta `.claude/`

Documentado por [[manthan-patel]] em [[2026-04-27_manthan-patel-pasta-claude]]:

| Subdiretório / Arquivo | Tipo | Papel |
|------------------------|------|-------|
| `CLAUDE.md` | Advisory | Regras e convenções que o modelo *pode* seguir — carregado sempre, não obrigatório |
| `hooks/` | Determinístico | Shell scripts que *sempre* executam em eventos de agente — o sistema força, a IA não escolhe |
| `commands/` | Atalhos | Slash commands `/` que disparam workflows predefinidos na sessão |
| `skills/` | Modular | Workflows reutilizáveis carregados sob demanda por description-matching |
| `agents/` | Isolado | Agentes com contexto próprio — o agente principal só recebe o resultado final |
| `plugins/` | Distribuição | Agrupa skills + agents + hooks + commands em artefato npm instalável |

**Distinção operacional crítica**: CLAUDE.md é advisory (o modelo lê e *pode* seguir); hooks são determinísticos (sempre executam, sem participação da IA). Desenvolvedores que tratam o CLAUDE.md como regras obrigatórias confundem os dois mecanismos.

**Princípio de design**: *"The folder structure IS the system"* — a organização física dos arquivos é a arquitetura de comportamento do agente.

> Ver taxonomia completa: [[agentes-ia]] — seção "Agent Development Kit"

## Segurança ao usar Claude Code

Documentado por [[lucas-garcia-pit]] em [[2026-04-15_lucas-garcia-pit-seguranca-claudecode]]:

- API keys nunca no front-end — sempre no servidor
- RLS (Row Level Security) ativo no Supabase — cada usuário vê apenas seus dados
- Lógica de preço, pagamento e regras de negócio exclusivamente no servidor
- Rate limiting por usuário/minuto nas APIs
- Webhooks com assinatura verificada (zero trust no cliente)

> Ver conceito completo: [[segurança-com-ia]]

## Boas práticas identificadas

- Dar contexto completo sobre o projeto e ICP antes de iniciar scraping de leads
- Usar o mesmo chat para evitar repetição de leads já capturados
- Escolher o modelo certo para cada tarefa (ver tabela acima)
- Usar `/compact` para compactar sessões longas antes de iniciar novo chat (comando built-in)
- Usar `/plan` antes de qualquer feature para evitar retrabalho por desalinhamento
- Ativar Auto Mode para evitar interrupções constantes de permissão em sessões longas
- Frontloading: enviar todas as instruções de uma vez em projetos novos, em vez de incrementalmente
- Configurar notificações via prompt: `"after every piece of work you do, please send me a notification"`
- Session handoff a ~12% da janela (120k/1M no Opus): resumo → `/clear` → nova sessão — [[nate-herk]]
- Subagents Parallel: um único comando pode disparar até 4 agentes trabalhando em tarefas diferentes simultaneamente — [[yik-chan]] confirma dado de [[nate-herk]]
- Usar `/re` (Rewind) após tentativas falhas para não deixar código errado no contexto
- Usar `/btw` para perguntas rápidas sem poluir o histórico da sessão
- Manter CLAUDE.md sob 200 linhas / ~2.000 tokens — carrega a cada sessão, bloat é custo constante
- Usar `.claudeignore` para excluir pastas/arquivos irrelevantes do repo
- Sessions chaining: sessão de discovery → sessão de planning → sessão de execution
- CLAUDE.md de [[boris-cherny]]: codificar Workflow Orchestration + Task Management + Core Principles no arquivo de configuração transforma o agente de "respondedor" em "executor autônomo estruturado"
- Git worktrees: `claude --work-tree [nome-feature]` cria workspace isolado em branch próprio; permite 3–5 sessões paralelas no mesmo projeto sem conflito — [[nate-herk]]
- Compact em ~60% (não esperar estourar); ao compactar, especificar o que preservar: `"/compact, mas mantém decisões de API"` — [[nate-herk]]
- Ultra think: digitar `ultra think` no prompt aloca orçamento máximo de thinking (~32.000 tokens); usar para arquitetura, debugging complexo, refatorações grandes — [[nate-herk]]
- Editar permissões explicitamente (allow list + deny list) como alternativa ao `--dangerously-skip-permissions`; deny list tem prioridade sobre allow list — [[nate-herk]]
- Screenshot self-check loop: build → screenshot → analizar → iterar; 3 passes antes do V1 entregue — [[nate-herk]]
- Agent teams: distintos de sub-agentes — agentes do time comunicam entre si, compartilham task list e podem atribuir trabalho uns aos outros — [[nate-herk]]
- Context7 MCP: injeta documentação atualizada e version-specific de libs no contexto antes de gerar código; resolve problema de training cutoff — [[context7]] via [[nate-herk]]

## Fontes

- [[2026-08-26_neeraj-chemburkar-10-skills-claude]]
- [[2026-05-03_nate-herk-6-habilidades-claude-code]]
- [[2026-03-19_leads-infinitos-cloudcode]]
- [[2026-03-28_prospecção-leads-claude-apify]]
- [[2026-04-11_transformacao-linkedin-ia]]
- [[2026-04-11_tokens-markdown]]
- [[2026-04-18_7-hacks-tokens-claude]]
- [[2026-02-25_idea-reality-mcp]]
- [[2026-03-11_ferramentas-dev-essenciais]]
- [[2026-03-22_redesenho-carreira-tim-ferriss]]
- [[2026-03-24_aprender-com-claude-6-prompts]]
- [[2026-03-26_certificacao-claude-architect]]
- [[2026-04-01_claude-fundador-startup-7-prompts]]
- [[2026-04-05_5-videos-especialista-claude]]
- [[2026-04-07_career-ops-busca-emprego-ia]]
- [[2026-04-11_seo-3-arquivos]]
- [[2026-04-14_marca-cloudcode-2horas]]
- [[2026-04-15_leads-qualificados-claudecode]]
- [[2026-04-16_wealth-protocol-naval]]
- [[2026-04-17_claude-update-task-assignment]]
- [[2026-04-17_prompts-renda-rapida]]
- [[2026-04-20_claude-ceo-7-prompts]]
- [[2026-04-12_graphify-memoria-infinita-claude]]
- [[2026-04-14_eduardo-santos-vibe-prospecting]]
- [[2026-04-22_sal-shirgaleev-5-comandos-claude]]
- [[2026-04-18_alex-finn-dicas-claude-code]]
- [[2026-04-20_nate-herk-gerenciar-limites-sessao]]
- [[2026-04-22_pabloinpublic-find-skills]]
- [[2026-04-16_yik-chan-100-recursos-ocultos-claude]]
- [[2026-04-21_ai-updater-cookbook-agente-dados]]
- [[2026-04-17_manthan-patel-claudemd-boris-cherny]]
- [[2026-04-26_coding-ai-fullstack-entrevistas-claude]]
- [[2026-04-27_nate-herk-32-hacks-claude-code]]
- [[2026-04-27_manthan-patel-pasta-claude]]
- [[2026-11-01_mateus-ferreira-travel-hacking-toolkit]] — plugin [[travel-hacking-toolkit]] (40+ skills de viagem/milhas)


## Claude Desktop com computer use (2026-11-09)

[[2026-11-09_harish-bhatt-7-prompts-wifi-claude]] usa o Claude Desktop com acesso ao computador para diagnosticar Wi-Fi (speed test, logs, dispositivos, agendamento semanal), sempre com aprovação antes de mudanças.

## Diagnóstico de Wi-Fi via Claude Code no Desktop (2026-11-14)

[[2026-11-14_arshman-khalid-wifi-claude-code]]: um único prompt no Claude Code roda speed test, lista dispositivos, checa canais vizinhos e aplica correções só após aprovação (relato: 23 mudanças, velocidade dobrada; não verificado).

## Animações por comando de barra (2026-12-02)

[[2026-12-02_gabriel-barbosa-comandos-animacao-claude-code]]: seis skills transformam pergunta, ideia, produto, rota ou números em animação explicativa. Não são comandos nativos; detalhes em [[claude-skills]].

## Integração de qualquer aplicativo via CLI gerada (2026-12-03)

[[2026-12-03_well-pires-cli-anything-claude-code]]: com o repositório [[cli-anything]], o comando `/cli-anything` gera uma linha de comando para aplicativos sem conector (locais ou logados no navegador). Alegação do autor, não medida: usa menos tokens que MCP.

## Claude num Echo Dot (2026-12-13)

[[2026-12-13_kelviorocha-echo-dot-assist-claude]]: no projeto [[echo-dot-assist]], o Claude Code baixa e conduz a instalação, e o Claude passa a responder por voz via [[home-assistant]].

## Auditoria de setup (2026-12-24)

[[2026-12-24_hamza-sghir-auditoria-setup-claude]]: skill que roda no Claude Code, checa todo o setup e limpa prompts, regras e ferramentas obsoletas. Não verificado.

## Rederive (2026-12-08)

[[2026-12-08_rick-morty-tech-rederive-entender-projeto-ia]]: skill [[rederive]] para entender e defender projetos construídos com Claude Code. Não verificado.

## Handy (2026-10-30)

[[2026-10-30_tunde-alao-handy-ditado-open-source]]: Claude Code usado para instalar o app [[handy]] por linguagem natural. Não verificado.

## Slash Brag (2026-10-22)

[[2026-10-22_tunde-alao-slash-brag-video-lancamento]]: skill [[slash-brag]] para vídeo de lançamento; ambiente inferido. Não verificado.

## Chamadas telefônicas via Bland (2026-12-25)

[[2026-12-25_rafael-valdes-brites-claude-liga-celular-bland]]: integração com a [[bland]] para o Claude ligar ao celular do usuário, esperar em filas e reservar mesas. Integração de terceiros, não verificada.

## Catálogos, finanças e conectores (2026-12-27)

Catálogo de 60 extensões, prompts de finanças pessoais, instalação de app de voz, conector do WhatsApp e 5 plugins. Nada verificado.

- [[2026-12-19_matheus-hunoff-100-coisas-instalar-claude]]
- [[2026-12-26_technology-10-prompts-financas-claude]]
- [[2026-10-23_tunde-anthony-voice-studio-local]]
- [[2026-12-26_alexandre-broggio-mcp-whatsapp-meta]]
- [[2026-12-26_louis-lee-25-plugins-claude-code]]

## Revisor de vídeos curtos (2026-12-28)

Claude planeja a semana e confere quadros a partir de um bloco de instruções.

- [[2026-12-23_nic-mauro-metodo-viral-mckeaveney-claude]]
- [[2027-01-01_sellbird-harvey-agente-cold-email-teste]]
