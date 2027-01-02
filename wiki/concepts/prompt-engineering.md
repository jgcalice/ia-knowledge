---
title: "Prompt Engineering"
type: concept
tags: [prompt-engineering, prompts, llm, claude, técnicas, plan-mode, self-checking, custom-instructions, image-generation, negative-prompt]
source_count: 47
last_updated: 2027-01-02
---

# Prompt Engineering

> **Fontes:** 3 | **Domínio:** Técnicas de uso de LLMs

## Definição

Conjunto de técnicas para estruturar instruções enviadas a LLMs de forma a obter resultados mais úteis, precisos e eficientes.

## Padrões documentados no wiki

### Prompts parametrizados
Prompts com campos obrigatórios a preencher. Reduzem ambiguidade e permitem reutilização:
- `[perfil LinkedIn]`, `[currículo]`, `[cargo-alvo]` — [[bruno-souza]]
- `[nicho]`, `[cidade]`, `[quantidade]` — [[hudson-brendon]]

### Prompts com constraints explícitas
Definir limites específicos melhora a saída:
- "até 120 caracteres" (headline LinkedIn)
- "menos de 2000 caracteres" (About LinkedIn)
- "3 versões com menos de 300 caracteres cada" (mensagens de referência)
→ [[2026-04-11_transformacao-linkedin-ia]]

### Prompts de sistema de comportamento
Instruções permanentes que mudam como o modelo responde:
- Método "Caveman": proíbe linguagem de preenchimento → reduz 30-50% dos tokens de output
- "Compact Skill": comprime histórico de conversa para continuidade entre sessões
→ [[2026-04-18_7-hacks-tokens-claude]]

### Prompts de compressão de documentos
Template para resumir documentos antes de enviar ao LLM principal:
```
Read this document end to end. Output a condensed plain-text version that preserves: 
(1) all factual claims, numbers, dates, and names; 
(2) every actionable instruction or recommendation; 
(3) the document's structure as short headings. 
Target 20 to 30 percent of the original length.
```
→ [[2026-04-18_7-hacks-tokens-claude]]

### Contextualização de ICP
Antes de scraping de leads: fornecer ao LLM contexto completo sobre o projeto, o ICP e o lead ideal. A qualidade do briefing determina a qualidade dos leads.
→ [[2026-03-19_leads-infinitos-cloudcode]]

## Princípio central

Prompts mais específicos e restritivos geralmente produzem resultados mais úteis e consomem menos tokens. A imprecisão no input gera imprecisão e verbosidade no output.

### Prompts com estrutura ROLE/TASK/STEPS/RULES/OUTPUT
Formato ultra-estruturado adotado em múltiplas fontes como padrão consolidado de prompts de alto desempenho para negócios:
- ROLE: define persona/especialidade do modelo (ex: "Paul Graham-style YC evaluator", "Tim Ferriss coach")
- TASK: objetivo claro em uma frase
- STEPS: sequência numerada de ações
- RULES: constraints explícitas (o que proibir — ex: "never say 'has potential but'")
- OUTPUT: formato exato esperado (ex: "Core Assumption > Fatal Flaws > Verdict")

Usar o nome de um investidor/especialista reconhecido como ROLE aumenta a especificidade — o modelo já carrega a semântica do estilo de raciocínio daquele referencial. O texto completo dos prompts do Wealth Protocol (Naval Ravikant) confirma o padrão: cada prompt combina ROLE filosófico + contexto pessoal substituível + tarefa analítica específica.

**Variante institucional**: o ROLE pode ser o nome de uma *firma* em vez de uma pessoa — especialmente poderoso em finanças, onde as metodologias das grandes casas (Goldman Sachs, Morgan Stanley, Bridgewater, BlackRock, Citadel) são públicas e estão no treinamento do modelo. "Você é um analista sênior de ações no Goldman Sachs" convoca stock screener completo com P/L, DCF, bull/bear case e nota de risco sem precisar descrever o método. → [[2026-04-26_faria-lima-elevator-ia-investimentos]] ([[faria-lima-elevator]])

→ [[2026-03-22_redesenho-carreira-tim-ferriss]], [[2026-04-16_wealth-protocol-naval]], [[2026-04-23_harry-validacao-startup-paul-graham]], [[2026-04-18_simplifying-ai-wealth-protocol-naval]], [[2026-04-23_ai-fied-riqueza-5-prompts-naval]] (3ª fonte confirmando o padrão Naval)

### Prompts sequenciais encadeados
4 prompts em sequência no mesmo chat, cada um dependendo do anterior:
- Prompt 1 identifica o que vender → Prompt 2 encontra mentor → Prompt 3 cria plano → Bônus corta o plano
→ [[2026-04-17_prompts-renda-rapida]]
→ Confirmado em prática por [[allessandra-sinisgalli]]: [[2026-04-30_allessandra-sinisgalli-15k-4-prompts]] — Claude fez perguntas de alinhamento antes de responder ao Prompt 1 e gerou artefatos concretos (script WhatsApp, oferta com garantia, matemática de contatos) ao adotar a persona de [[alex-hormozi]] no Prompt 3.

### Prompts de análise estratégica de negócios
7 prompts com saída ultra-estruturada (tabelas, seções nomeadas, limite de palavras) para análise de mercado, priorização de problemas e escalonamento:
→ [[2026-04-01_claude-fundador-startup-7-prompts]], [[2026-04-20_claude-ceo-7-prompts]]

### Prompts de execução de modelo de negócio
Cada prompt orquestra um pipeline completo (conteúdo → distribuição → automação → monetização) em uma única chamada: ideia → título → estrutura → estratégia de venda → integrações.
→ [[2026-04-07_5-negocios-automatizados-ia]]

### Palavras-gatilho (ativadores semânticos)
Uma única palavra anexada ao prompt ativa um framework que o modelo já conhece, mudando o pipeline de resposta antes da geração. Exemplos documentados: **MECE**, **Confidence Level**, **5 Whys**, **Invert**, **ELI5**, **Artefato**. Distinto dos prompts estruturados — aqui o poder está em uma palavra reconhecível que carrega toda a semântica do framework.
→ [[2026-04-08_gatilhos-cognitivos-claude]]

### Skills como palavras-gatilho formalizadas
[[claude-skills]] são a evolução industrial da palavra-gatilho: cada skill tem nome, frases de ativação e `Search Tag`, distribuídas em marketplaces como [[smithery]] (128k+ skills). Feature Forge, Spec Miner, The Fool, Architecture Designer, API Designer e Microservice Architect são exemplos catalogados.
→ [[2026-04-07_claude-skills-product-managers]]

### Prompts parametrizados encadeados para pipeline produto-marketing
7 prompts em sequência onde cada um alimenta o seguinte: ideia → build → bio → carrossel → caption → reel → DM. Parâmetros padronizados (`[target audience]`, `[niche]`, `[product name]`, `[transformation]`) garantem reuso entre projetos.
→ [[2026-04-17_mini-web-app-claude]]

### Comandos como interface de instrução estruturada
Comandos built-in do Claude Code funcionam como prompts de sistema permanentes ou contextuais:
- `/plan` — força mapeamento completo (etapas, arquivos, decisões) antes de qualquer código → elimina retrabalho por desalinhamento
- `#` — adiciona regra permanente ao rulebook em 3 segundos, sem editar CLAUDE.md manualmente
- `/review` — prompt de QA profundo embutido: audita todo o codebase, não só o arquivo aberto
→ [[2026-04-22_sal-shirgaleev-5-comandos-claude]]

### Adaptive Thinking via Prompts
Com Opus 4.7, o extended thinking não tem mais toggle de UI — é controlado exclusivamente por linguagem natural no prompt:
- Tarefa complexa / desafiadora: `"think carefully step by step"`
- Tarefa simples / trivial: `"prioritize responding quickly rather than thinking deeply"`

Combinado com `/effort`, o usuário controla dois eixos independentes:
- **Esforço total na tarefa** → `/effort` (low → max)
- **Profundidade de raciocínio por microtarefa** → instrução de thinking no prompt

→ [[2026-04-18_alex-finn-dicas-claude-code]]

### Frontload Information
Opus 4.7 é superior na capacidade de seguir instruções longas e complexas fornecidas de uma vez só. Melhor prática: enviar todas as especificações, restrições e requisitos em um único prompt inicial em vez de incrementalmente. Em Auto Mode, o modelo executa o plano completo sem interrupções.
→ [[2026-04-18_alex-finn-dicas-claude-code]]

### Diagnóstico pelo ângulo do usuário-alvo (Recruiter Perspective)
Em vez de pedir ao LLM para "melhorar" um texto, solicitar que ele simule o julgamento de quem vai ler o texto (e.g., recrutador, cliente, investidor) antes de qualquer reescrita. Sequência: diagnóstico honesto → reescrita. Evita otimizar na direção errada.
→ [[2026-04-16_sanskaar-singh-linkedin-prompts]] | [[sanskaar-singh]]

### Entrega em espectro de versões
Para decisões com componente criativo (headline, copy, pitch), pedir N versões ao longo de um espectro explícito (e.g., "de conservador a ousado"). Devolve a decisão criativa final ao usuário, que escolhe o ponto do espectro que prefere.
→ [[2026-04-16_sanskaar-singh-linkedin-prompts]]

### Frameworks de raciocínio como ativadores semânticos (Mental Models)
Nomes de frameworks de raciocínio já conhecidos pelo modelo funcionam como ativadores de modo — uma palavra muda o pipeline de resposta sem precisar explicar o método. Seis documentados:

| Palavra | Efeito | Quando usar |
|---------|--------|-------------|
| **Steelman** | Constrói o argumento mais sólido possível em favor da ideia | Testar decisão antes de executar |
| **Rubber Duck** | Faz perguntas para o usuário descobrir a resposta sozinho | Pensar em voz alta, não receber solução pronta |
| **SCAMPER** | Gera variações sistemáticas (Substitute, Combine, Adapt, Modify, Put to other uses, Eliminate, Reverse) | Travado, precisa de ângulos novos |
| **Force Multiplier** | Identifica a alavanca de maior impacto entre todas as iniciativas | Muitas frentes abertas, pouco foco |
| **Red Team** | Ataca a ideia buscando todas as vulnerabilidades, sem filtro | Apresentar plano para quem vai tentar destruí-lo |
| **Devil's Advocate** | Assume posição contrária à premissa definida com argumentos reais | Testar crença específica (cirúrgico, vs. Red Team que é total) |

Steelman e Red Team são opostos complementares: usados em sequência cobrem todo o espectro de revisão crítica.
→ [[2026-04-22_castilho-6-palavras-claude]] | [[castilho]]

### Slash-command style activators (pseudo-comandos informais)

Variação das palavras-gatilho com prefixo `/` para comunicar o modo desejado ao Claude. Distintos dos comandos reais do Claude Code CLI ([[2026-04-22_sal-shirgaleev-5-comandos-claude]]) e das palavras-gatilho em texto ([[2026-04-08_gatilhos-cognitivos-claude]], [[2026-04-22_castilho-6-palavras-claude]]).

13 pseudo-comandos documentados:

| Comando | Modo ativado |
|---------|-------------|
| `/godmode` | Modo agressivo/poderoso — maximiza impacto |
| `/devil` | Visão oposta (≈ Devil's Advocate) |
| `/10x` | Reescreve 10x mais conciso e afiado |
| `/pitch` | Pitch de 30s para investidor/cliente |
| `/ghost` | Resposta human-like |
| `/compare` | Análise lado-a-lado |
| `/scout` | Identifica riscos e pontos cegos (≈ Red Team) |
| `/artifacts` | Constrói apps ao vivo no chat |
| `/ooda` | Loop OODA para problemas complexos |
| `/critique` | Encontra falhas e melhora |
| `/explainlikeim5` | Explicação ultra-simples (≈ ELI5) |
| `/brief` | Resposta mais curta possível |
| `/teacher` | Modo mentor/debate |

> ⚠️ Esses comandos são **informais** — não são comandos nativos do Claude Code CLI. Funcionam como ativadores semânticos com prefixo "/" onde vários são equivalentes a ativadores já documentados: `/devil` ≈ Devil's Advocate, `/scout` ≈ Red Team ([[castilhoia]]), `/explainlikeim5` = ELI5 ([[adriano-couto]]). O valor é a notação mnemônica com barra, que torna o ativador mais reconhecível.
→ [[2026-04-22_ai-developer-claude-secret-codes]] | [[ai-developer-js]]

**Expansão: taxonomia de 89 comandos em 11 categorias** — [[beyond-intelligence]] publica referência mais ampla com 89 entradas organizadas em: Start & Create, Focus & Context, Think & Solve, Write & Edit, Organize & Structure, Code & Tech, Data & Analysis, Automate & Integrate, Personalize & Control, Learn & Research, Collaborate & Share + Power Shortcuts (bônus). O valor não está em cada entrada individual (a distinção entre comando nativo CLI e pseudo-comando é ignorada no post), mas na **taxonomia** como mapa mental dos modos de uso do Claude — da criação ao compartilhamento.
→ [[2026-04-28_beyond-intelligence-comandos-claude]] | [[beyond-intelligence]]

**4ª confirmação: rigor analítico e anti-alucinação como códigos** — [[eduardo-cavalcanti]] documenta 20 (de uma lista de 50) pseudo-comandos com prefixo `/`, explicitamente descritos pelo autor como convenção instalável pelo próprio usuário — não comandos nativos de nenhum modelo — e agnósticos de plataforma (funcionam em ChatGPT, Claude e Gemini). Organizam-se em quatro funções: rigor analítico (`/EXPERT`, `/CRITIC`, `/DEEP`, `/RISK`, `/CHANCE`, `/DEVIL`), decisão (`/DECISION`, `/COMPARE`, `/ALT3`, `/PLAN`, `/REVIEW`, `/ASK3`), ensino/verificação (`/TEACHER`, `/SOURCE`, `/RESEARCH`, `/CHECKLIST`) e formato de entrega (`/CANVAS`, `/VISUAL`, `/HANDOFF`, `/NATURAL`). Duas contribuições novas ao padrão:
- **`/SOURCE` e `/RESEARCH` formalizam anti-alucinação como código** — "só afirma o que tem fonte com link e data" e "cruza 5 fontes e mostra onde divergem" — primeira vez que pseudo-comandos endereçam invenção de fatos diretamente, em vez de tom ou formato.
- **`/HANDOFF` introduz portabilidade *entre modelos*** (empacotar a conversa para colar em outro LLM), distinto do [[otimização-de-tokens|session handoff]] de [[nate-herk]], que resume contexto *dentro da mesma sessão* para liberar janela de tokens — objetivos diferentes (trocar de fornecedor vs. economizar tokens) usando o mesmo nome.

`/ASK3` formaliza como código de 5 caracteres o princípio "perguntar antes de responder", visto de forma verbal no threshold de 95% de confiança de [[nate-herk]]. `/DEVIL` sobrepõe Devil's Advocate ([[castilho]]); `/CRITIC`/`/REVIEW` sobrepõem o padrão "Rasga isso" ([[nate-herk]]).
→ [[2026-08-21_eduardo-cavalcanti-20-codigos-secretos]] | [[eduardo-cavalcanti]]

### Brand Voice Document em Projects
Persistir estilo de escrita, palavras proibidas e regras de tom como documento permanente no Claude Projects — elimina a necessidade de repetir o briefing de voz a cada prompt. Padrão distinto do CLAUDE.md (focado em regras de código): aqui o objetivo é calibrar o modelo para produção de conteúdo.
- **Learn Your Voice**: colar 10 posts próprios → "write every future post in this style" — o modelo aprende o estilo e o Projects o retém
- **Style Preset Switcher**: salvar 5 estilos distintos em Projects e alternar por comando
→ [[2026-04-16_yik-chan-100-recursos-ocultos-claude]]

### Persona Mode e Output Constraints
Duas técnicas nomeadas para controle fino da saída do modelo:
- **Persona Mode**: "act as a senior strategist" — instrução de papel que ativa um conjunto de comportamentos sem precisar descrever cada um
- **Output Constraints**: limite explícito de palavras (ex: "less than 100 words") — reduz verbosidade e força síntese
→ [[2026-04-16_yik-chan-100-recursos-ocultos-claude]] | confirma padrão de [[adriano-couto]]

### CLAUDE.md como sistema de instruções permanentes de orquestração (Boris Cherny)

[[boris-cherny]] (Anthropic) documenta que o CLAUDE.md pode codificar não só regras de código, mas um sistema completo de autonomia operacional em três camadas:

**Core Principles** — comportamentos de raciocínio aplicados a toda tarefa:
- **Simplicity First**: a menor mudança que funciona — zero over-engineering
- **No Laziness**: identificar causa raiz, nunca criar patch temporário
- **Minimal Impact**: tocar apenas o que a tarefa exige — sem side effects

**Workflow Orchestration** — quando e como escalar o processo:
- Entrar em plan mode antes de qualquer tarefa não trivial; replanejar se algo quebrar
- Usar sub-agentes para manter o contexto principal limpo e fazer análises em paralelo
- Manter ciclo de autoaperfeiçoamento: atualizar lições e revisar frequentemente
- Corrigir bugs e testes com falha de forma autônoma, sem pedir ajuda

**Task Management** — sequência de 6 passos obrigatórios:
1. Planejar Primeiro → 2. Verificar o Plano → 3. Rastrear Progresso → 4. Explicar Mudanças → 5. Documentar Resultados → 6. Capturar Lições

Diferencial vs. CLAUDE.md de configuração: a maioria das fontes do wiki usa CLAUDE.md para persistir regras de projeto; Boris Cherny usa para persistir *meta-comportamentos* — como o agente deve pensar e operar em qualquer projeto.

→ [[2026-04-17_manthan-patel-claudemd-boris-cherny]] | [[manthan-patel]] | [[boris-cherny]]

### Prompts como substitutos de serviços profissionais de alto custo

LLMs internalizaram décadas de literatura especializada de múltiplos domínios profissionais. Prompts parametrizados com os mesmos inputs que um profissional coletaria numa consulta inicial reproduzem a qualidade do serviço a custo zero. Padrão documentado em fitness:

```
Audit these exact inputs: age [age], fitness level [level], goal [goal], 
available days [days per week], equipment access [equipment] and time 
per session [minutes]. Design a workout program so perfectly matched 
to these inputs that generic plans feel embarrassing next to it.
```

O campo `[...]` é um dado de anamnese; o modelo preenche o protocolo com conhecimento que o profissional cobraria $200/hora para aplicar. A lógica escala para nutrição, planejamento financeiro pessoal e advocacia básica.
→ [[2026-04-14_arising-ai-fitness-7-prompts]] | [[arising-ai]]

Confirmação em domínio de consumo (viagem): [[bestapps-ai]] documenta 7 prompts que convocam `analista profissional de preços de voos` para replicar know-how de agentes especializados — hidden routes, geo-pricing, fare rules, timing sweet spot. Primeira aplicação B2C do padrão (domínios anteriores eram B2B: finanças institucionais, fitness, engenharia). Diferencial de design: Prompt 5 (fare rules) categoriza cada estratégia em **Legitimate optimization / Against T&Cs but not illegal / Off-limits** — primeira vez no wiki que um prompt delimita explicitamente a linha ética entre otimização e fraude.
→ [[2026-05-25_bestapps-7-prompts-voos]] | [[bestapps-ai]] | [[viagem-com-ia]]

### Prompts de geração de imagem — estrutura e negative prompts

[[artificial-intelligence-ai]] documenta o primeiro conjunto de prompts para **modelos de imagem** (vs. modelos de texto) no wiki — especificamente para geração de headshots profissionais com IA.

**Estrutura canônica** (comum aos 10 estilos documentados):
1. **Intenção visual**: `Create a [style] portrait of the person in the uploaded character reference photo`
2. **Preservação de identidade**: `KEEP THE FACIAL FEATURES THE SAME AS IN THE ORIGINAL` — constraint obrigatória em todos os prompts
3. **Postura e expressão**: corpo, ombros, mãos, inclinação da cabeça, expressão — descrição física detalhada
4. **Vestuário e cenário**: outfit + background com nível de detalhe que orienta o estilo visual
5. **Iluminação**: tipo de luz, contraste, mood
6. **Câmera**: Phase One XF / Sony A7R V / Canon EOS R5 / Nikon Z8 / RED V-Raptor — câmeras de alto nível como sinalizadores de qualidade semântica para o modelo
7. **Negative prompt**: `no facial alteration, no age changes, no weight changes, no body distortion, no cartoonish styling or beauty filters, no excessive skin smoothing, no blurring, no noise, no text, no logos, no watermarks, no artifacts`

**O negative prompt como padrão de design**: especificar explicitamente o que *não* fazer é tão importante quanto descrever o que fazer — previne distorções, artefatos e alterações indesejadas de features físicas. Padrão novo no wiki; distinto do negative prompting verbal para LLMs.

**Câmera como proxy de qualidade**: nomear uma câmera Phase One XF ou RED V-Raptor não instrui o modelo tecnicamente — instrui semanticamente. O modelo associa esses equipamentos a fotografias de alta qualidade e aplica estética correspondente. Análogo ao padrão ROLE para LLMs: nomear quem usa o equipamento (fotógrafo editorial, diretor de cinema) carrega mais semântica que descrever o efeito.

→ [[2026-06-02_artificial-intelligence-ai-headshots]] | [[artificial-intelligence-ai]] | [[carreira-com-ia]]

### Skills como pipeline de conteúdo parametrizado (Founder's stack)
[[paras-madan]] documenta 3 skills que codificam pipelines completos de produção de conteúdo e análise:
- **LinkedIn Post Generator:** qualquer input (blog, PR, frase) → detecção automática de hook + arco narrativo + formato (Founder/Ship, Insight, Product Launch) → post publicável
- **Reddit ICP Monitor:** prompt permanente de escuta → score 1-5 por post → resposta útil (score ≥ 4) sem autopromoção
- **Google Trends SEO:** query de tendência → breakout keyword → outline SEO completo

Diferencial vs. prompts únicos: são skills instaláveis, não prompts que o usuário mantém — o pipeline fica encapsulado na skill.
→ [[2026-04-18_paras-madan-top5-skills-founders]]

### Plan mode como disciplina de workflow

([[nate-herk]], [[2026-04-27_nate-herk-32-hacks-claude-code]])

> Complementa e expande o padrão documentado em [[sal-shirgaleev]] e [[boris-cherny]]

Plan mode (`Shift+Tab`) muda o comportamento do Claude antes de qualquer código:
- Claude lê, pesquisa e mapeia etapas, mas **não escreve uma linha de código**
- Faz perguntas clarificadoras e alinha a abordagem completa primeiro
- Resultado documentado: reduz drasticamente o número de rodadas de revisão por desalinhamento

Técnica complementar — **tratar Claude como desenvolvedor júnior**: dar problemas em vez de comandos diretos. "Como devemos tratar o rastreamento de crescimento?" (problema) vs "Escreva uma função que faça X" (comando). Quando Claude raciocina sobre a abordagem, a qualidade do output melhora — mesma lógica do plan mode, em nível de raciocínio.

### 95% de confiança como threshold de alinhamento

([[nate-herk]], [[2026-04-27_nate-herk-32-hacks-claude-code]])

Dois pontos de aplicação do mesmo princípio:
- **Pré-execução**: `"Faça perguntas até ter 95% de confiança de que entendeu exatamente o que preciso"` — alinhamento antes de qualquer ação
- **Durante execução**: `"Não avance para o próximo to-do até ter 95% de confiança que o atual está correto"` — verificação inline baked no plano

O conceito de bake self-checking no plano de execução é uma evolução da lista de to-dos padrão: em vez de construir e entregar para feedback humano, o agente constrói, checa, corrige e só então reporta.

### Ciclo de melhoria contínua: challenge → update

([[nate-herk]], [[2026-04-27_nate-herk-32-hacks-claude-code]])

Quando o modelo dá output mediano, push back agressivo produz resultado dramaticamente melhor:
- "Rasga isso. Faça uma versão mais elegante." / "Não é bom o suficiente. Tente uma abordagem completamente diferente."
- Segunda tentativa com barra mais alta usa a tentativa anterior como negative example implícito

**O ciclo não termina aí**: ao receber algo melhor, instruir o Claude a atualizar a skill ou o CLAUDE.md para não repetir o padrão ruim. O feedback do usuário vira **melhoria permanente** do comportamento do agente — não apenas uma correção pontual.

Isso conecta com o princípio de autoaperfeiçoamento documentado em [[boris-cherny]]: o agente deve atualizar lições de forma contínua, não só quando explicitamente instruído.

### "Referência famosa como gancho" para coleção de prompts

Padrão de marketing consolidado por [[ai-fied]]: usar o nome de uma figura histórica ou de negócios amplamente reconhecida (Charlie Munger, Naval Ravikant, Dan Koe) como ancoragem de atenção para um conjunto de prompts ROLE/TASK/STEPS/RULES/OUTPUT. O conteúdo central são os prompts — a referência funciona como wrapper de autoridade. Três iterações confirmadas:
- [[2026-04-23_ai-fied-riqueza-5-prompts-naval]] — Naval Ravikant + riqueza
- [[2026-04-30_ai-fied-dan-koe-negocio-solo]] — Dan Koe + one-person business
- [[2026-05-08_ai-fied-munger-5-prompts]] — Charlie Munger + 5 domínios (escrita, aprendizado, competição, ações, impostos)

O padrão é distinto dos "prompts para pensar como fundador $100M" de [[evolving-ai]] / [[business-bulls]] — lá a referência é implícita; aqui é explícita e é o gancho principal do title card.

### "Act like a senior engineer" — prompts de papel em engenharia de software

([[harish-bhatt]], [[2026-05-25_harish-bhatt-11-prompts-engenharia-software]])

Extensão do padrão [[Persona Mode e Output Constraints]] aplicada exaustivamente ao domínio de engenharia de software: 11 prompts que convocam papéis completos de engenheiro sênior, cada um com missão específica e lista de entregáveis estruturada. A abertura invariável é `"Act like a senior [papel]"` — suficiente para convocar décadas de best practices sem descrevê-las.

Estrutura padrão de cada prompt:
1. `"Act like a senior [full-stack engineer / systems architect / debugging expert / frontend engineer / technical lead]"`
2. Missão explícita: o que deve ser analisado ou construído
3. Constraint de escopo: `"Do not change functionality. Only upgrade [code quality / architecture / performance]."`
4. Lista de entregáveis: bullets específicos (architecture breakdown, root cause analysis, edge case analysis, etc.)
5. Fecho de expectativa: `"Build it like a real startup that could scale to millions of users."` / `"Think deeply before making changes."`

**Variantes documentadas:**

| Prompt | Papel convocado | Entregável chave |
|--------|----------------|-----------------|
| Startup MVP | Full-stack engineer como equipe completa | system architecture + DB schema + API + UI + production code |
| Code audit | Senior engineer em codebase desconhecido | bad architecture + duplicate logic + bottlenecks + refactoring plan |
| Debugging | Production debugging expert | root cause + failure explanation + edge cases + fixed code |
| Performance | Performance optimization engineer | bottlenecks + memory leaks + rendering issues + otimized code |
| Clean architecture | Software architect | nova folder structure + módulos desacoplados + código refatorado |
| Backend | Systems architect | system architecture + API design + DB schema + caching strategy |
| Frontend | Senior frontend engineer | reusable components + accessibility + loading/empty/edge states |
| Technical Lead | AI Technical Lead Mode | clarifying questions + challenge de decisões + 5-year thinking |

**Padrão singular — simulação de equipe de 4 engenheiros em um único prompt** (Prompt 7): instrui o Claude a assumir quatro papéis em sequência — Architect (design escalável) → Engineer (implementação) → Reviewer (code review sênior) → Optimizer (performance final). Cada papel critica e melhora o trabalho do anterior. Equivale a uma sessão de code review multi-perspectiva em uma única chamada, sem orquestração de sub-agentes.

**AI Technical Lead Mode** (Prompt 9): antes de qualquer código, o Claude deve fazer perguntas clarificadoras, desafiar decisões ruins, identificar riscos de escalabilidade e pensar como se fosse manter o produto por 5 anos. Aplicação prática do princípio de [[boris-cherny]] de "entrar em plan mode antes de qualquer tarefa não trivial".

→ [[2026-05-25_harish-bhatt-11-prompts-engenharia-software]] | [[harish-bhatt]]

### STAR como instrução explícita de estrutura de resposta

[[roshan-krishna]] documenta o primeiro uso no wiki onde o método STAR é invocado como **instrução direta ao modelo** (não apenas mencionado). O Prompt 2 da sequência de entrevistas instrui: "Use STAR method for behavioral questions. Keep answers under 90 seconds when spoken aloud. Flag any question where you need a personal story from me and write [INSERT YOUR STORY] as a placeholder."

Três padrões emergentes documentados aqui:
1. **STAR como constraint de estrutura de output** — o framework é passado como regra de formatação, não como pedido de explicação
2. **Limite temporal verbal (90s)** — constraint de duração para resposta oral, não textual. Primeiro uso no wiki de limite baseado em tempo de fala
3. **Placeholder como delegação parcial** — `[INSERT YOUR STORY]` externaliza a parte que o LLM não pode preencher (memória episódica pessoal) sem interromper o fluxo de geração

O Prompt 4 ("Brutal Mode") acrescenta uma instrução anticomplacência explícita — "Don't go easy on me" — combinada com score numérico 0-10 e versão reescrita 9+. Padrão de feedback estruturado acionável: nota + diagnóstico + solução imediata.

→ [[2026-05-18_roshan-krishna-5-prompts-entrevista]] | [[roshan-krishna]]

### Custom Instructions como modo persistente de persona — Founder Thinking Mode

([[prakash-kumar]], [[2026-05-29_prakash-kumar-founder-thinking-mode]])

Extensão do padrão [[Persona Mode e Output Constraints]] ([[yik-chan]]) para um nível estrutural mais profundo: em vez de incluir o ROLE em cada prompt individual, a instrução é instalada nas **Custom Instructions** do Claude — tornando-se o modo padrão de toda sessão.

**Prompt de ativação (instalar nas Custom Instructions):**
```
You are now in Founder Thinking Mode. Think like a first-principles operator 
who has built and exited companies. When I give you a problem — don't give 
generic advice. Give me the exact decision a seasoned founder would make. 
Include trade-offs, risks, and what most people miss. Start every response 
with: 'Here's what I'd actually do.'
```

**Três inovações técnicas documentadas:**

1. **Custom Instructions como instalação permanente de ROLE**: diferente dos prompts de sessão documentados até aqui (onde o ROLE é especificado a cada conversa), aqui o modo é instalado uma vez e herdado por todas as conversas subsequentes — sem precisar repetir o briefing
2. **"Here's what I'd actually do." como constraint de comprometimento**: abertura obrigatória que força o modelo a dar recomendação específica, eliminando hedging e evasividade ("it depends", "there are many factors") — variante do padrão de Output Constraints
3. **Cobertura sistemática de 5 domínios de decisão do founder**: stress test do modelo, gap competitivo, decisão paralisada (kill the spiral), receita oculta e contratação — cada um com um prompt parametrizado de 2–4 linhas

**Distinção dos padrões anteriores:**
- Vs. [[evolving-ai]] / [[business-bulls]] ("7 prompts de estratégia"): aqueles são prompts estruturados ROLE/TASK/STEPS para análise de mercado e escalonamento; aqui o modo substitui a necessidade de estruturar o ROLE em cada prompt — o usuário simplesmente descreve o problema
- Vs. [[brand-voice-document-projects]] (Brand Voice em Projects): aquele persiste estilo de escrita para produção de conteúdo; este persiste persona de raciocínio para tomada de decisão

→ [[2026-05-29_prakash-kumar-founder-thinking-mode]] | [[prakash-kumar]]

### Constraints de tom emocional em prompts de comunicação

([[hollyfield-la]], [[2026-06-15_hollyfield-la-7-prompts-emprego]])

Extensão do padrão "Output Constraints" aplicada ao **registro emocional**, não ao formato ou ao comprimento. Em vez de especificar "250 palavras" ou "em 3 bullets", a constraint define como o output deve *soar*:

- `"Caloroso, confiante, sem parecer desesperado."` (follow-up pós-candidatura)
- `"Termine com um pedido de baixa fricção."` (cold outreach)

**Distinção dos outros constraints documentados**: Output Constraints anteriores no wiki limitam tamanho ou estrutura — aqui a restrição é sobre o estado emocional que a mensagem deve transmitir ao leitor. O modelo é instruído como redator de comunicação estratégica, não como gerador de texto. Essa abordagem é análoga ao "Don't go easy on me" de [[roshan-krishna]], que instrui um *modo comportamental*, não um formato de saída.

**Constraint de canal** também documentada nesta fonte: `"Menos de 75 palavras"` para mensagem fria ao hiring manager via LinkedIn — limite funcional baseado no comportamento real do destinatário (mensagens longas são ignoradas), não apenas em preferência estética.

→ [[2026-06-15_hollyfield-la-7-prompts-emprego]] | [[hollyfield-la]]

## Fontes

- [[2026-03-19_leads-infinitos-cloudcode]]
- [[2026-04-11_transformacao-linkedin-ia]]
- [[2026-04-18_7-hacks-tokens-claude]]
- [[2026-03-22_redesenho-carreira-tim-ferriss]]
- [[2026-04-16_wealth-protocol-naval]]
- [[2026-04-17_prompts-renda-rapida]]
- [[2026-04-01_claude-fundador-startup-7-prompts]]
- [[2026-04-20_claude-ceo-7-prompts]]
- [[2026-03-24_aprender-com-claude-6-prompts]]
- [[2026-03-13_estrutura-de-prompt-6-partes]]
- [[2026-04-07_5-negocios-automatizados-ia]]
- [[2026-04-08_gatilhos-cognitivos-claude]]
- [[2026-04-07_claude-skills-product-managers]]
- [[2026-04-17_mini-web-app-claude]]
- [[2026-04-22_sal-shirgaleev-5-comandos-claude]]
- [[2026-04-18_alex-finn-dicas-claude-code]]
- [[2026-04-16_sanskaar-singh-linkedin-prompts]]
- [[2026-04-22_castilho-6-palavras-claude]]
- [[2026-04-23_harry-validacao-startup-paul-graham]]
- [[2026-04-16_yik-chan-100-recursos-ocultos-claude]]
- [[2026-04-18_simplifying-ai-wealth-protocol-naval]]
- [[2026-04-17_manthan-patel-claudemd-boris-cherny]]
- [[2026-04-26_faria-lima-elevator-ia-investimentos]]
- [[2026-04-14_arising-ai-fitness-7-prompts]]
- [[2026-04-27_nate-herk-32-hacks-claude-code]]
- [[2026-04-30_allessandra-sinisgalli-15k-4-prompts]]
- [[2026-04-22_ai-developer-claude-secret-codes]]
- [[2026-05-25_harish-bhatt-11-prompts-engenharia-software]]
- [[2026-05-25_bestapps-7-prompts-voos]]
- [[2026-05-18_roshan-krishna-5-prompts-entrevista]]
- [[2026-05-29_prakash-kumar-founder-thinking-mode]]
- [[2026-06-15_hollyfield-la-7-prompts-emprego]]
- [[2026-08-21_eduardo-cavalcanti-20-codigos-secretos]]


## Prompts com restrição de aprovação (2026-11-09)

[[2026-11-09_harish-bhatt-7-prompts-wifi-claude]]: 7 prompts de diagnóstico de rede para Claude Desktop, cada um terminando com "não altere/não envie sem minha aprovação" e usando placeholders como `[X Mbps]`. Padrão human-in-the-loop para prompts agênticos.

## Lote de 2026-12-27

10 prompts de finanças com campos entre colchetes para dados reais.

- [[2026-12-26_technology-10-prompts-financas-claude]]

## Espelho em três passos (2026-12-21)

Padrões nunca ditos, ponto cego e futuro em dois cenários. Ver [[2026-12-21_tres-prompts-o-que-a-ia-sabe-sobre-voce]].
