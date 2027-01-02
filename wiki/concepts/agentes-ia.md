---
title: "Agentes de IA"
type: concept
tags: [agentes-ia, claude-code, automação, multi-agent, subagentes, tokens, ia-empresarial, claude-managed-agents, agent-teams, git-worktrees, hooks, plugins, skills, comportamento-default]
source_count: 41
last_updated: 2027-01-02
---

# Agentes de IA

> **Fontes:** 10 | **Domínio:** Arquitetura de sistemas de IA

## Definição

Sistemas baseados em LLMs que executam tarefas de forma autônoma, podendo integrar ferramentas externas, chamar outros agentes e tomar decisões sequenciais sem intervenção humana constante.

## O que foi documentado

### Claude como agente executor (não apenas chat)
[[ross-fledderjohn]] documenta mudança fundamental: Claude está migrando de ferramenta de conversa para ferramenta de delegação de trabalho:
- Antes: "converse com Claude"
- Agora: "atribua trabalho ao Claude"
→ [[2026-04-17_claude-update-task-assignment]]

### Arquitetura multi-agent para branding
[[rafael-brandao]] usa 120+ agentes especializados em pipeline para criar marca completa em 2h:
- Time de Brand → essência da marca
- Time de Copy → textos
- Time de Design → brandbook
→ [[2026-04-14_marca-cloudcode-2horas]]

### Agentes para busca de emprego
[[career-ops]] usa Claude Code para orquestrar pipeline de job search: escaneamento, avaliação, customização de currículo, rastreamento
→ [[2026-04-07_career-ops-busca-emprego-ia]]

### Cursos para aprender a construir agentes
- Nick Saarev: subagentes, agent teams, MCP (4h, YouTube)
- Greg Isenberg: "Building AI Agents that actually work"
- KJ Rainey: "Claude Cowork: Zero to Working AI Employee"
→ [[2026-04-05_5-videos-especialista-claude]]

### Agentes como serviço B2B (AIaaS)
[[bruno-wambier]] formaliza o modelo **Agente-as-a-Service**: IA configurada para atender empresas no WhatsApp — responde clientes, agenda, gera leads, vende — cobrada como assinatura mensal (~R$297/mês/cliente). Primeira menção no wiki a agente IA como **produto comercial empacotado**, não como ferramenta interna.
→ [[2026-04-07_5-negocios-automatizados-ia]]

### Claude Skills como micro-agentes distribuíveis
[[aashish-pahwa]] cataloga 6 skills (Feature Forge, Spec Miner, The Fool, Architecture Designer, API Designer, Microservice Architect) — cada uma opera como micro-agente especializado ativado por frase-gatilho. Marketplaces como [[smithery]] têm 128k+ skills — evidência de ecossistema maduro de agentes compartilháveis.
→ [[2026-04-07_claude-skills-product-managers]]

### Interoperabilidade entre labs rivais via plugin oficial
[[neeraj-chemburkar]] documenta o [[codex-plugin-cc]] — plugin oficial da **OpenAI** que roda o Codex dentro do [[claude-code]] (`/codex:review`, `/codex:adversarial-review`, `/codex:rescue`), funcionando na camada gratuita do ChatGPT. Primeiro caso no wiki de uma lab construindo integração oficial *dentro* do produto de uma concorrente direta — o padrão de "segunda opinião entre agentes" ([[claude-code]] `/ultra review`) agora existe também **entre modelos de labs diferentes**, não só entre instâncias do mesmo modelo.
→ [[2026-08-26_neeraj-chemburkar-10-skills-claude]]

### GSD — mecânica interna do workflow de 5 fases
A mesma fonte detalha pela primeira vez a estrutura interna do [[gsd]] (citado antes só como item de stack por [[nate-herk]]): 5 comandos dedicados (`/gsd-discuss-phase` → `/gsd-plan-phase` → `/gsd-execute-phase` → `/gsd-verify-work` → `/gsd-ship`), com a fase Execute descrita como "sub-agentes frescos em paralelo" — confirma o padrão de sub-agente-por-tarefa já documentado na Técnica #8 de [[otimização-de-tokens]].
→ [[2026-08-26_neeraj-chemburkar-10-skills-claude]]

### Conflito de atenção quando micro-agentes se sobrepõem
[[fabiano-carvalho]] documenta o reverso da distribuição em massa de skills: se várias skills atacam o **mesmo ponto de decisão** (ex: estética visual), elas competem pelo mesmo espaço de atenção do contexto e o resultado deixa de ser reprodutível entre sessões. Mitigação proposta: instalar uma micro-agente por vez, testar contra uma tarefa conhecida, comparar saídas, só então adicionar a próxima — disciplina equivalente a testar uma mudança de cada vez em qualquer sistema multi-agente.
→ [[2026-09-07_skills-design-conflito-atencao]]

### Sub-agentes como estratégia de token management
([[nate-herk]], [[2026-04-20_nate-herk-gerenciar-limites-sessao]])

Além de paralelizar trabalho, sub-agentes são uma estratégia primária para economizar tokens:
- Cada sub-agente tem **janela de contexto própria e fresca** — o agente principal não acumula o trabalho interno
- Podem usar modelos mais baratos: *"spin up a sub agent to summarize this using Haiku"*
- Analogia: pesquisador interno — o chefe só recebe o resumo, não lê os 50 artigos junto

Prompt simples de delegação: `"Spin up a sub agent to [tarefa] and make sure that sub agent is using Haiku"`

Dado confirmado por [[yik-chan]] ([[2026-04-16_yik-chan-100-recursos-ocultos-claude]]): a feature "Subagents Parallel" suporta **até 4 agentes simultâneos** em tarefas diferentes com um único comando.

### Meta-skill de descoberta: find-skills

([[pablo-in-public]], [[2026-04-22_pabloinpublic-find-skills]])

Com 128k+ skills publicadas, o gargalo deixou de ser "não existir skills" e passou a ser "não saber qual instalar". A `find-skills` (Vercel Labs) é uma meta-skill que resolve isso: busca entre todas as outras usando linguagem natural dentro do Claude Code, eliminando busca cega e leitura de documentações extensivas.

Padrão novo no wiki: **skill como orquestradora de descoberta de outras skills** — uma camada meta no ecossistema de agentes distribuíveis.

### Dado empírico empresarial: agentic = 71% vs 40%

([[stanford-digital-economy-lab]], [[2026-04-01_enterprise-ai-playbook-stanford]])

Primeiro dado empírico em larga escala no wiki sobre uso agêntico de IA em empresas (51 cases, abr/2026):

| Nível | Definição | % dos casos | Ganho mediano |
|---|---|---|---|
| **Agentic** | Ações autônomas, multi-step, end-to-end sem intervenção | **20%** | **71%** |
| High Automation | IA >80%, humano revisa exceções | 34% | 40% |
| Human-in-Loop | IA + humano em cada output | 46% | 22% |

**Características compartilhadas pelos casos agênticos bem-sucedidos:**
1. Alto volume + repetitivo
2. Critérios de sucesso claros (sim/não)
3. Erros recuperáveis
4. Acesso a dados em múltiplos sistemas

**Caso emblemático**: rede de 25 supermercados com IA agêntica que **substituiu o procurement manager** — prevê demanda, decide o que comprar, quando, de qual fornecedor. Resultado: -40% desperdício, -80% stockouts, EBITDA dobrou. *Pequeno varejista alcançando margens próximas do líder de mercado.*

**Horizonte agêntico crescendo exponencialmente** (METR, fev/2026): janela de tarefas que modelos frontier completam autonomamente **dobra a cada ~7 meses**. Em 2026 chegou a **15 horas de trabalho humano experiente** — habilita mais casos para a coluna agêntica.

Padrão emergente: agentic AI **não é uma nova UI**, é **redefinição do papel de humanos e máquinas** no workflow. Companies passaram a tratar IA como extensão do time, não só ferramenta.

### CLAUDE.md de Boris Cherny: orquestração como configuração de agente

([[manthan-patel]], [[2026-04-17_manthan-patel-claudemd-boris-cherny]])

[[boris-cherny]] (Anthropic) documenta que sub-agentes no CLAUDE.md têm motivação distinta da economia de tokens de [[nate-herk]]:

- **Contexto limpo**: o agente principal não acumula histórico de trabalho interno dos sub-agentes
- **Paralelismo**: análises e tarefas independentes executadas simultaneamente

Além dos sub-agentes, o arquivo de [[boris-cherny]] codifica um ciclo de autoaperfeiçoamento (auto-improvement loop) como comportamento padrão do agente — atualizar lições e revisar padrões de forma contínua. É o primeiro registro explícito no wiki de um ciclo de melhoria configurado no agente, não só executado manualmente pelo usuário.

**Princípio de impacto mínimo aplicado a agentes autônomos**: "Minimal Impact" — tocar apenas o que a tarefa exige — é especialmente crítico para agentes que operam com Auto Mode, pois reduz o risco de side effects não intencionais em sessões longas sem supervisão.

### Claude Managed Agents: runtime hospedado para agentes com estado

([[ai-updater]], [[2026-04-21_ai-updater-cookbook-agente-dados]])

A Anthropic lançou cookbook oficial demonstrando **Claude Managed Agents** — runtime hospedado que elimina a necessidade de montar stack própria de agentes:

| Conceito | Papel |
|----------|-------|
| **Agent** | Modelo + system prompt + tools + MCP servers + skills |
| **Environment** | Container reutilizável com dependências pré-instaladas (pandas, plotly) |
| **Session** | Instância do agente em execução num environment + arquivos montados |
| **Events** | Troca de mensagens entre app e agente (`user.message`, `agent.message`, tool calls) |

Ferramentas nativas (`agent_toolset_20260401`): `bash`, `read`, `write`, `edit`, `glob`, `grep`, `web_fetch`, `web_search`

**Caso de uso demonstrado**: análise de CSV → relatório HTML interativo com gráficos. Padrão de 5 passos: criar environment → criar agent → upload dataset → criar session + enviar tarefa → stream da execução.

**Impacto arquitetural**: diferente de construir um agente do zero (ferramentas customizadas, gerenciamento de estado manual), Managed Agents fornece plataforma gerenciada com observabilidade nativa via Console (`sessions.events.stream()` mostra tool calls e tokens ao vivo).

### Multi-agent orchestration: 20 agentes em paralelo e playbook solo de $10K/mês

([[artificial-intelligence-business]], [[2026-05-15_ai-business-empresa-1b-agentes]])

Em maio de 2026 a Anthropic ativou orquestração de **até 20 agentes especializados em paralelo** num único problema — o dado mais alto registrado no wiki (anterior: 4 sub-agentes via [[yik-chan]]). O contexto é a aposta de Dario Amodei: empresa de $1B por uma única pessoa até o fim de 2026.

**O que muda com Claude Managed Agents**: Anthropic gerencia a camada de execução (sandboxed environments, gerenciamento de estado, tool connections, recuperação de erros). O operador define *o que* o agente faz; a plataforma cuida do *como*. Diferente do cookbook de análise de dados ([[ai-updater]]), aqui o foco é o modelo de negócio viabilizado pela plataforma, não a arquitetura técnica.

**MCP como camada de conexão**: é a primeira fonte do wiki que apresenta MCP explicitamente como o protocolo que transforma agente isolado em agente conectado ao stack real de uma empresa (Slack, Google Drive, Gmail). Um "bare agent" apenas pensa e escreve; um agente conectado via MCP age dentro do negócio.

**Stack encadeada como produto**:
- Um agente = ferramenta que economiza tempo
- Três agentes encadeados = **negócio** (output de um vira input do próximo)
- Infraestrutura que compõe valor sem supervisão ativa — "runs on Anthropic's cloud"

**Playbook de 7 passos (sem código, alvo $10K/mês)**:

| Passo | Ação | Princípio |
|-------|------|-----------|
| 1 | Escolher UMA tarefa semanal repetitiva | Foco — não cinco tarefas |
| 2 | Escrever JD como contratação real (especificidade) | Especificidade separa bom de ruim |
| 3 | Build no Claude Desktop → Cowork → pasta → testar | Sem código na fase inicial |
| 4 | Conectar via MCP (Slack, Drive, Gmail) | Agente conectado age; isolado só escreve |
| 5 | Quebrar de propósito (5x em dados reais, refinar) | Cada falha melhora o prompt |
| 6 | Agendar (diário/semanal, roda na nuvem) | Funciona dormindo |
| 7 | Empilhar 3 agentes encadeados | Stack = produto, não ferramenta |

**Distinção em relação aos casos anteriores**: enquanto [[manthan-patel]] / [[boris-cherny]] documentam a arquitetura interna de agentes (Agent Development Kit, CLAUDE.md, hooks), este playbook foca no *modelo de negócio* viabilizado pela plataforma — o arquétipo "Solo Founder com Managed Agents" onde o agente não serve outros, mas compõe o valor como infraestrutura própria.

### Agent teams: comunicação entre agentes

([[nate-herk]], [[2026-04-27_nate-herk-32-hacks-claude-code]])

Sub-agentes funcionam em paralelo mas **não se comunicam**. Agent teams resolvem isso:
- Todos os agentes do time compartilham task list e podem se comunicar entre si
- Podem atribuir trabalho uns aos outros — não depende do agente principal como intermediário
- É possível falar diretamente com agentes individuais do time, não só com o agente central
- Mais caros e com execução mais longa, mas produzem output mais coeso para projetos grandes e interdependentes

**Distinção clara documentada pela primeira vez no wiki:**
| | Sub-agentes | Agent teams |
|---|---|---|
| Comunicação | Não se comunicam | Comunicam entre si |
| Task list | Cada um tem a sua | Compartilhada |
| Atribuição | Pelo agente central | Qualquer agente pode atribuir |
| Custo | Menor | Maior |
| Melhor para | Tarefas paralelas independentes | Projetos grandes e interdependentes |

### Git worktrees: isolamento por branch para sessões paralelas

([[nate-herk]], [[2026-04-27_nate-herk-32-hacks-claude-code]])

Alternativa/complemento aos sub-agentes para trabalho paralelo no mesmo projeto:
- `claude --work-tree [nome-feature]` cria workspace isolado em branch próprio (eficiente — não copia a pasta)
- Abrir outro terminal com nome de feature diferente = branch diferente, sem conflito
- 3–5 sessões paralelas no mesmo projeto sem sobrescrever trabalho uma da outra
- Merge das branches ao terminar — fluxo Git padrão

**Distinção vs sub-agentes**: worktrees isolam **por branch** (arquivos do filesystem); sub-agentes isolam **por contexto** (janela de tokens). Usos complementares, não excludentes.

### Pipeline de vendas agêntico: SDR + Analisador + Consultor

([[jordan-lee]], [[2026-04-15_jordan-lee-vendas-sistema-ia]])

Primeiro sistema do wiki com **três agentes especializados em sequência cobrindo um funil comercial completo**:

| Agente | Input | Output | Papel no funil |
|--------|-------|--------|---------------|
| **AI SDR** | Lista de prospects | Chamada agendada | Topo — outreach e qualificação |
| **Sales Call Analyzer** | Gravação da chamada | Relatório: dores, objeções, posicionamento do follow-up | Meio — inteligência pós-chamada |
| **AI Consultant** | Transcript da chamada | Proposta personalizada com solução mapeada | Fundo — fechamento |

Padrão convergente com [[stanford-digital-economy-lab]]: os casos agênticos mais eficazes têm critérios de sucesso claros, alto volume, erros recuperáveis e acesso a dados em múltiplos sistemas — todas as características presentes aqui.

**Distinção em relação a AIaaS de [[bruno-wambier]]**: aquele usa agente de WhatsApp como produto empacotado (resposta a clientes existentes); este usa pipeline de agentes para **adquirir novos clientes** — o funil de aquisição é agêntico, não só a entrega.

### Claude como gestor autônomo com dinheiro real: multi-agent debate em produção

([[roman-khaneichuk]], [[2026-04-14_roman-khaneichuk-claude-portfolio]])

Primeiro caso no wiki de Claude *executando trades* com capital real ($50.000) sem supervisão humana — 30 agentes especializados debatem bull vs bear para cada ativo antes de qualquer decisão de portfólio. Qualquer pessoa pode espelhar os trades automaticamente via app [[autopilot]]. Cruzamento entre padrão de debate multi-agent e execução financeira real.

→ Documentado em detalhe em [[finanças-com-ia]] (6º ângulo).

### Multi-agent debate para trading: TradingAgents

([[paras-madan]], [[2026-04-30_paras-madan-repos-monetizacao]])

[[tradingagents]] é o maior projeto open-source agêntico por stars documentado no wiki (55.700 stars). Diferente dos sistemas anteriores, onde agentes executam tarefas em sequência ou paralelo, aqui o mecanismo central é o **debate**:

- Agentes especializados (fundamentos, sentimento, técnica, gestão de risco) discutem em tempo real
- O consenso emergente via debate — não o output de um agente único — é a decisão de trading
- Suporte multi-plataforma: DeepSeek, Gemini, Anthropic, Qwen, Azure
- `pip install tradingagents`

**HKUDS/AI-Trader** complementa como plataforma: qualquer agente IA se integra lendo um arquivo `SKILL.md` — protocolo análogo ao CLAUDE.md de [[boris-cherny]], mas para sistemas de trading. Backend FastAPI mantém dashboard de preços e histórico de lucros ao vivo.

**Padrão novo**: SKILL.md como **protocolo de integração de agentes em sistemas financeiros** — o arquivo define as capacidades do sistema e qualquer agente que o leia pode participar imediatamente.

### Agent Development Kit: arquitetura em 5 camadas

([[manthan-patel]], [[2026-04-30_manthan-patel-agent-development-kit]])

Primeira taxonomia completa de infraestrutura de agente documentada no wiki — 5 camadas com localização, função e artefatos próprios:

| Camada | Nome | Papel | Onde vive |
|--------|------|-------|-----------|
| 1 | **CLAUDE.md** | Memória/Constituição — carregado sempre, define regras e convenções | `~/.claude/CLAUDE.md` (global) + `.claude/CLAUDE.md` (projeto) |
| 2 | **Skills** | Conhecimento modular — ativado por description-matching, carregado só quando necessário | `~/.claude/skills/` |
| 3 | **Hooks** | Controle determinístico — shell scripts (não-IA) disparados em eventos de agente | Scripts com matcher + command |
| 4 | **Subagents** | Delegação — contexto próprio e fresco; pai só vê o resultado final | Arquivo `*.md` de definição por papel |
| 5 | **Plugins** | Distribuição — pacote npm com manifest.json; agrupa skills + agents + hooks + commands | `plugin.json` → npm |

**Hooks — detalhe técnico (inédito no wiki):**

Cinco tipos de evento disponíveis: `PreToolUse.sh`, `PostToolUse.sh`, `SessionStart.sh`, `Stop.sh`, `SubagentStop.sh`. Cada hook tem um matcher (padrão de chamada de ferramenta — wildcard, regex ou exato) e um command (shell script que define a regra). É a camada que converte intenções em obrigações — o agente não escolhe, o sistema força.

**Distinção Skills vs Subagents**: Skills injetam contexto na sessão principal (o agente principal executa com mais conhecimento); Subagents criam uma sessão filho isolada que retorna uma única mensagem. São complementares: uma skill pode instruir como delegar, um subagent executa a delegação.

**Plugins como ecossistema distribuível**: a analogia npm é intencional — skills e agentes viram artefatos versionados, assinados e instaláveis por toda a equipe. Complementa o marketplace [[smithery]] (128k+ skills): smithery é a camada de descoberta, plugins são a camada de distribuição interna.

**Clarificação operacional — CLAUDE.md advisory vs. hooks determinísticos** ([[manthan-patel]], [[2026-04-27_manthan-patel-pasta-claude]]):

O post de 2026-04-27 torna explícito o que o ADK deixava implícito: *"CLAUDE.md is advisory. hooks are deterministic."* A distinção é crítica para quem implementa:

- **CLAUDE.md** → o modelo *lê* e *pode* seguir; é uma recomendação codificada, não uma obrigação executável
- **Hooks** → shell scripts que o *sistema* executa; a IA não participa da decisão de rodá-los ou não

Consequência prática: regras que o desenvolvedor quer garantir (ex: "nunca commitar sem passar nos testes") devem estar em hooks, não no CLAUDE.md. O CLAUDE.md é para convenções e contexto; hooks são para invariantes.

O post ancora as 5 camadas abstratas em localizações físicas concretas: `hooks/`, `commands/`, `skills/`, `agents/`, `plugins/` — tornando o ADK implementável sem ambiguidade. Princípio de design formulado: *"The folder structure IS the system"*.

### Ruflo: camada de orquestração externa com roteamento automático de modelo

([[duncan-rogoff]], [[2026-05-03_duncan-rogoff-ruflo-claude-code]])

[[ruflo]] (`ruvnet/ruflo`, 38.2K⭐, #1 GitHub em mai/2026) é uma camada de orquestração open-source que se instala sobre o Claude Code via um único `init` command, fornecendo um "sistema nervoso" de mais de 100 agentes auto-organizáveis.

**Mecanismo central — roteamento automático por complexidade:**
- Ruflo lê o task e decide automaticamente qual modelo usar
- Tarefas simples → modelos baratos (ex: Haiku); tarefas complexas → modelos poderosos (ex: Opus)
- Sem intervenção do dev: *"The routing happens automatically. You just write code."*

**Resultados declarados:**
- Custos de tokens caem até **50%**
- Uso do Claude Code estende até **250%** por sessão
- Agentes compartilham memória → sistema fica mais inteligente a cada run

**Distinção dos padrões anteriores do wiki:**

| | Sub-agentes nativos | Agent teams | Ruflo |
|---|---|---|---|
| Onde vive | Dentro da sessão Claude | Dentro da sessão Claude | Camada externa (projeto) |
| Roteamento de modelo | Manual pelo dev | Manual pelo dev | **Automático por complexidade** |
| Coordenação | Pelo agente central | Entre si | 100+ agentes auto-organizáveis |
| Instalação | Nenhuma | Nenhuma | `init` command |

> ⚠️ Complementa (e não substitui) as técnicas de [[nate-herk]]: enquanto GSD e session handoff gerenciam tokens *dentro* da sessão, Ruflo age como **infraestrutura de pré-roteamento** que reduz tokens *antes* de a sessão crescer.

### GSD: context engineering como garantia de qualidade

([[nate-herk]], [[2026-05-03_nate-herk-6-habilidades-claude-code]])

O plugin GSD (get-shit-done-cc) formaliza sub-agentes como **infraestrutura de qualidade**, não só de economia de tokens:

- Problema: **context rot** a partir de ~50% da janela → código piora, Claude esquece requisitos, pula etapas, corta atalhos
- Mecanismo: cada tarefa recebe um sub-agente com janela de contexto **completamente fresca** — o agente principal não acumula o histórico de execução interno
- Quality gates automáticos integrados:
  - *Scope protection*: detecta quando o planejador dropa silenciosamente um requisito
  - *Security enforcement*: ancora verificações ao threat model sem que o dev precise checar manualmente
- Modo autônomo: entrega uma spec → o sistema planeja, executa, commita e avança
- **Custo explicitado**: os sub-agentes gastam tokens — mas o tradeoff é os tokens vs. as horas de retrabalho por esquecimento

> Complementa a análise de sub-agentes de [[nate-herk]] em [[2026-04-20_nate-herk-gerenciar-limites-sessao]] (perspectiva: economia de tokens) e de [[boris-cherny]] em [[2026-04-17_manthan-patel-claudemd-boris-cherny]] (perspectiva: contexto limpo + paralelismo). O GSD adiciona uma terceira perspectiva: **qualidade garantida por design de contexto**.

### Novos arquétipos de agente: e-mail, hedge fund autônomo, browser anti-bot e vídeo para agentes

([[bestapps-ai]], [[2026-05-01_bestapps-ferramentas-open-source]]) — **confirmado por [[growai]], [[2026-05-08_growai-10-ferramentas-gratuitas]]**

Três arquétipos inéditos no wiki:

**Agentic Inbox** (`cloudflare/agentic-inbox`, 1.8k⭐) — agente de e-mail auto-hospedado no Cloudflare Workers:
- Cada e-mail tem banco de dados próprio (isolamento de estado por thread)
- Lê o inbox, esboça respostas automáticas e deploya com um clique
- Modelo de receita: produtos white-label de gestão de e-mail com IA
- Distinção dos agentes anteriores: não opera um funil de vendas ([[jordan-lee]]) nem analisa dados ([[ai-updater]]) — gerencia comunicação assíncrona de forma autônoma

**Autohedge** (`The-Swarm-Corporation/Autohedge`, 1.9k⭐) — fundo hedge autônomo com inteligência de enxame:
- Um swarm de agentes analisa mercados e executa trades na blockchain Solana sem intervenção humana
- O usuário define a estratégia em linguagem natural; o sistema constrói e opera o fundo
- Extensão do padrão "debate entre agentes" já documentado em [[tradingagents]]: aqui o debate culmina em execução autônoma on-chain, sem botão de aprovação humana
- Primeira menção no wiki de agente com execução financeira autônoma em blockchain

**CamoFox Browser** (`jo-inc/camofox-browser`, 3.4k⭐) — camada de acesso para agentes de scraping:
- Fork do Firefox que falsifica fingerprints de browser e expõe REST API
- Agentes de IA chamam a API para acessar sites que bloqueiam bots normalmente
- Habilita agentes de pesquisa e scraping em targets protegidos por Cloudflare e similares
- Distinção: não é um agente — é infraestrutura que habilita agentes a agirem onde não conseguiriam
- **Confirmado por [[cooper-simson]]** ([[2026-06-01_cooper-simson-7-repos-substituem-saas]]): descrito como "browser para workflows de IA que impede que seus agentes sejam bloqueados ao extrair leads da web" — caso de uso específico de extração de leads, complementando o framing de scraping geral da fonte anterior

**Vibe Trading** (3.6k⭐) — estratégia por linguagem natural com debate de 29 equipes:
- Input: estratégia em inglês simples → 29 equipes de agentes debatem e validam
- Output: backtesting em ações/cripto/forex + exportação para TradingView/MetaTrader sem chaves de API
- Complementa [[tradingagents]] (debate focado em sentimento/técnica/fundamentos) com uma camada de linguagem natural na entrada e exportação para plataformas profissionais na saída

**Hyperframes** (`heygen-com/hyperframes`, 12.6k⭐) — produção de vídeo nativa para agentes IA:
- Input: HTML → Output: MP4 sem timeline editor
- Agentes de IA já produzem HTML; Hyperframes converte esse output em vídeo automaticamente
- Usos: conteúdo social, ads, demos de produto em escala
- Padrão arquitetural: ferramenta de *output* de agentes (não de input) — expande o que o agente consegue entregar além de texto e código

### Agent Browser (`vercel-labs/agent-browser`, 34k⭐) — automação de browser com agente real

[[bestapps-ai]] documenta o Agent Browser como CLI de automação de browser para agentes IA:
- Opera uma janela real do Chrome como um humano faria — não simula, executa
- Recebe instruções em linguagem natural e executa tarefas web de forma autônoma
- Funciona em background: o criador configura a tarefa e o agente executa enquanto dorme
- 114 colaboradores, 2k forks — produto de escala real (Vercel Labs)

**Diferença em relação a headless scraping**: enquanto Firecrawl extrai dados para análise, Agent Browser *age* no browser — preenche formulários, navega em fluxos autenticados, opera interfaces que bloqueiam scraping simples.

→ [[2026-05-28_bestapps-5-repos-potencializam-claude]]

### Postiz + Claude: pipeline multi-agente de gestão de conteúdo em mídias sociais

([[ask-gpts]], [[2026-05-28_ask-gpts-postiz-social-media]])

[[postiz]] introduz um novo arquétipo de pipeline agêntico no wiki: **AI-managed content systems** para mídias sociais — onde múltiplos agentes especializados operam o ciclo completo de criação e distribuição de conteúdo de forma autônoma:

| Agente | Papel |
|--------|-------|
| Agente de criação | Escreve o conteúdo (Claude ou outro LLM) |
| Agente de agendamento | Decide quando e onde publicar via Postiz API/Agent CLI |
| Agente de análise | Monitora performance nas 30+ plataformas via analytics do Postiz |
| Agente de otimização | Ajusta estratégia com base nos dados de desempenho |

**Distinção dos arquétipos anteriores**:
- Diferente do Agent Browser (opera browser para tarefas avulsas), o Postiz pipeline é um sistema *persistente* que opera continuamente
- Diferente do pipeline de vendas de [[jordan-lee]] (SDR + Analisador + Consultor), aqui o output final é conteúdo distribuído, não contrato assinado
- Primeiro arquétipo do wiki onde o *canal de distribuição* (mídias sociais × 30 plataformas) é gerenciado por agentes

**Integração técnica**: Postiz conecta via Agent CLI, Public API, [[n8n]] e Make.com — qualquer desses pontos de entrada pode ser o dispatcher de um agente.

→ [[2026-05-28_ask-gpts-postiz-social-media]]

### OpenWA: WhatsApp como canal de comunicação para agentes de IA

([[marc-kaz]], [[2026-06-14_marc-kaz-openwa-api-whatsapp]])

[[openwa]] adiciona o canal WhatsApp ao repertório de surface de comunicação de agentes. Via REST API + Webhooks, um agente Claude pode enviar e receber mensagens WhatsApp de forma autônoma — sem custo por mensagem (self-hosted, MIT).

**Padrão de integração**:
- Agente Claude chama o REST API do OpenWA para enviar mensagem (outbound)
- Webhook do OpenWA dispara o agente quando uma mensagem chega (inbound)
- Resultado: loop de comunicação bidirecional completamente agêntico no WhatsApp

**Casos de uso documentados no wiki**:
- Outreach de leads (extensão dos Métodos 1–5 de [[geração-de-leads-com-ia]]) via mensagem personalizada por WhatsApp
- Onboarding de clientes do AIaaS R$297/mês de [[bruno-wambier]]
- Notificações de portfólio do sistema de [[roman-khaneichuk]] via WhatsApp em vez de app proprietário

**Distinção do Postiz** ([[postiz]], canal mídias sociais): o Postiz gerencia publicação em 30+ plataformas abertas; o OpenWA é específico para a mensageria privada bidirecional do WhatsApp — comunicação direta com o usuário, não broadcasting.

→ [[2026-06-14_marc-kaz-openwa-api-whatsapp]]

## Langflow e awesome-mcp-servers: descoberta e construção visual de agentes

([[wesley-lemes]], [[2026-08-30_wesley-lemes-repos-github-economia]])

Duas ferramentas novas cobrem extremos complementares do ciclo de vida de um agente:

- **[[langflow]]** — construtor visual (drag-and-drop) de agentes de IA e pipelines RAG, publicável diretamente como API ou servidor MCP. Primeira ferramenta *low-code* de construção de agentes documentada no wiki, reduzindo a barreira técnica em relação aos frameworks baseados em código/prompt já catalogados (Superpowers, GSD, Ruflo).
- **[[awesome-mcp-servers]]** — catálogo aberto com milhares de servidores MCP para conectar agentes a navegadores, bancos de dados e outros sistemas. Complementa [[smithery]] (marketplace comercial de Skills/MCPs) com um modelo de curadoria comunitária.

→ [[2026-08-30_wesley-lemes-repos-github-economia]]

## Agente de voz para pré-venda (recepcionista + SDR)

[[2026-12-15_bruno-folle-agente-de-voz-sdr-julia]] demonstra um agente de voz que liga para o lead após o formulário, confirma segmento, dor e faturamento, não informa preço, investiga a objeção e agenda a reunião oferecendo três horários, inclusive com troca de data no meio da ligação. É o primeiro agente de voz do wiki. Demonstração feita pelo vendedor da solução; stack, custo e taxa de erro não informados.

## Agentes especializados com nota final (avaliação imobiliária)

[[2026-12-17_danilo-brisola-ai-real-estate-avaliador]]: cinco agentes (comparáveis, aluguel, bairro, cenários, mercado) produzem insumos que são consolidados numa nota 0-100 e num PDF. Limitação: dados dos EUA; no Brasil é estimativa.

## Avaliação contínua (evals)

Agentes e skills em produção precisam de avaliação contínua para melhorar; ver [[evals-de-agentes]] e o caso [[uber]] (5 mil+ skills) em [[2026-12-21_bernardo-precht-evals-agentes-uber]].

## Fontes

- [[2026-08-30_wesley-lemes-repos-github-economia]]
- [[2026-08-26_neeraj-chemburkar-10-skills-claude]]
- [[2026-09-07_skills-design-conflito-atencao]]
- [[2026-06-14_marc-kaz-openwa-api-whatsapp]]
- [[2026-05-28_ask-gpts-postiz-social-media]]
- [[2026-05-28_bestapps-5-repos-potencializam-claude]]
- [[2026-05-08_growai-10-ferramentas-gratuitas]]
- [[2026-05-03_nate-herk-6-habilidades-claude-code]]
- [[2026-05-01_bestapps-ferramentas-open-source]]
- [[2026-04-30_manthan-patel-agent-development-kit]]
- [[2026-04-30_paras-madan-repos-monetizacao]]
- [[2026-04-15_jordan-lee-vendas-sistema-ia]]
- [[2026-04-17_claude-update-task-assignment]]
- [[2026-04-14_marca-cloudcode-2horas]]
- [[2026-04-07_career-ops-busca-emprego-ia]]
- [[2026-04-05_5-videos-especialista-claude]]
- [[2026-04-07_5-negocios-automatizados-ia]]
- [[2026-04-07_claude-skills-product-managers]]
- [[2026-04-20_nate-herk-gerenciar-limites-sessao]]
- [[2026-04-22_pabloinpublic-find-skills]]
- [[2026-04-16_yik-chan-100-recursos-ocultos-claude]]
- [[2026-04-01_enterprise-ai-playbook-stanford]]
- [[2026-04-21_ai-updater-cookbook-agente-dados]]
- [[2026-04-17_manthan-patel-claudemd-boris-cherny]]
- [[2026-04-27_nate-herk-32-hacks-claude-code]]
- [[2026-04-27_manthan-patel-pasta-claude]]

- [[2026-11-14_arshman-khalid-wifi-claude-code]] — agente de diagnóstico de rede doméstica: mede, investiga, propõe e só aplica com aprovação
- [[2026-12-15_bruno-folle-agente-de-voz-sdr-julia]] — agente de voz inbound/outbound que qualifica e agenda

- [[2026-12-13_kelviorocha-echo-dot-assist-claude]] — assistente de voz doméstico: LLM num Echo Dot controlando dispositivos via [[home-assistant]]
- [[2026-12-21_bernardo-precht-evals-agentes-uber]] — evals como diferencial: loop de avaliação e melhoria de skills

### Agente que liga (2026-12-25)

[[2026-12-25_rafael-valdes-brites-claude-liga-celular-bland]]: via [[bland]], o agente faz chamadas reais — espera em filas, reserva mesas e liga ao usuário quando trava numa tarefa longa (human-in-the-loop por voz). Não verificado.

## Extensões e canais para agentes (2026-12-27)

Subagents e MCPs organizados por função; conector do WhatsApp Business atribuído à Meta.

- [[2026-12-19_matheus-hunoff-100-coisas-instalar-claude]]
- [[2026-12-26_alexandre-broggio-mcp-whatsapp-meta]]

## Curso de Stanford CS329Z (2026-12)

Aulas abertas sobre construção de agentes, de RAG e ferramentas até avaliação e segurança. Ver [[2026-12-25_curso-stanford-engenharia-de-agentes-cs329z]].

## Agente de vendas por e-mail (2027-01-01)

[[sellbird]] prospecta e responde, e passa ao humano o que não sabe. Ver [[2027-01-01_sellbird-harvey-agente-cold-email-teste]].
