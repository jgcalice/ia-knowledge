---
title: "Overview — IA Knowledge Base"
type: overview
last_updated: 2027-01-02
source_count: 170

---

# Overview — IA Knowledge Base

> Wiki iniciado em 2026-04-21 | 141 fontes ingeridas | Domínio: IA Aplicada a Negócios, Carreira, Gestão, Produto, **Adoção Empresarial**, **Finanças**, **Bem-estar**, **SEO + Conteúdo**, **IA Local**, **Viagem**, **Segurança/Compliance**, **Imagem com IA**, **Comunicação/WhatsApp** e **Stack de Ferramentas para Vibe Coders (iOS e Web)**

## Tese atual

O conteúdo de IA consumido até agora orbita em torno de **cinco domínios práticos**:

1. **Como gerar mais leads com menos esforço** — usando LLMs + scraping de Google Maps e APIs
2. **Como usar Claude de forma mais eficiente** — reduzindo consumo de tokens e escolhendo ferramentas certas
3. **Como acelerar carreira e aumentar renda** — LinkedIn, busca de emprego automatizada, certificações, redesenho estratégico
4. **Como construir negócios com IA** — estratégia de mercado, branding, SEO e automação de processos
5. **Como organizações adotam IA em escala** — playbook empresarial, mudança organizacional, escolha de modelo, dado como moat (NOVO via [[stanford-digital-economy-lab]])

---

## Clusters de conhecimento

### Cluster 1: Geração de Leads com IA
**Conceito central:** [[geração-de-leads-com-ia]]

Três métodos documentados, padrão similar, ferramentas diferentes:
- **Método 1**: [[claude-code]] + [[api-file]] → [[google-maps]] → leads enriquecidos ([[lucas-garcia-pit]])
- **Método 2**: [[claude-code]] + [[apify]] → [[google-maps]] → leads organizados ([[hudson-brendon]])
- **Método 3**: Skill "lista de alto valor" + API → leads com dados completos incluindo LinkedIn ([[flavio-rafael]])
- **Método 4**: [[vibe-prospecting]] (Conector Claude.ai web) + prompt → leads por nicho/cargo/cidade, gratuito e sem CLI ([[eduardo-santos]])

- **Método 5**: Prompts + ChatGPT/Claude → identificar negócios #6–20 no Maps → prospecção + entrega de serviço GMB ($500–$1K/mês retainer) ([[derek-gray]]); **sweet spot pattern** documentado na 3ª fonte: 5+ anos, <80 reviews, sem site, 3.9+ ⭐ → 25–30 leads de um nicho/cidade

**Síntese**: [[comparação-métodos-leads]]

---

### Cluster 2: Otimização de Tokens
**Conceito central:** [[otimização-de-tokens]]

Três fontes convergem no mesmo problema:
- **Documentos**: usar [[markitdown]] ou modelo intermediário antes de enviar PDFs ([[rafael-brandao]], [[evolving-ai]])
- **Prompts**: ser conciso, proibir linguagem de preenchimento ([[evolving-ai]])
- **Modelo**: escolher Haiku/Sonnet/Opus conforme a tarefa ([[evolving-ai]])
- **Contexto**: compactar sessões longas com Compact Skill ([[evolving-ai]])
- **Grafo de conhecimento**: [[graphify]] mapeia o workspace e reduz tokens em 71,5x → 20.000 → 280/sessão ([[marc-cleroux]]); confirmado com 110.416 estrelas e **apoio do Y Combinator** ([[neeraj-chemburkar]])
- **Session handoff**: custo é exponencial (98,5% dos tokens = rereading); context rot degrada acurácia de 92%→78%; sessões devem ser reiniciadas a ~12% via handoff estruturado ([[nate-herk]])
- **Claude Mem**: primeira solução de memória cross-session totalmente automática — SQLite + busca vetorial, 10x menos tokens de startup; auto-gera CLAUDE.md por pasta ([[nate-herk]])
- **GSD como context engineering**: sub-agentes frescos por tarefa + quality gates automáticos (scope protection + security enforcement) — custo em tokens aceito para eliminar retrabalho por context rot ([[nate-herk]])
- **Ruflo (roteamento automático)**: camada de orquestração externa `ruvnet/ruflo` roteia tasks automaticamente para o modelo mais barato compatível com a complexidade → -50% tokens, +250% uso por sessão ([[duncan-rogoff]])

---

### Cluster 3: Carreira e LinkedIn com IA
**Conceito central:** [[carreira-com-ia]]

Sistema completo documentado — da visibilidade à estratégia de longo prazo:

| Camada | O que faz | Fonte |
|--------|-----------|-------|
| Visibilidade (LinkedIn) — Abordagem 1 | 5 prompts por formato/constraint para reescrever headline, about, skills, experiência | [[bruno-souza]] |
| Visibilidade (LinkedIn) — Abordagem 2 | Diagnóstico recruiter-first + 5 versões em espectro + keywords por JD | [[sanskaar-singh]] |
| Busca automatizada v1 | Career Ops terminal: 700+ vagas avaliadas, currículo ATS por vaga | [[career-ops]] |
| Busca automatizada v2 | Career Ops plugin: LinkedIn scraping → scoring → ATS → STAR → outreach → negociação | [[arshman-khalid]] |
| Candidaturas personalizadas (sem código) | JD → Claude extrai skills → reescreve currículo → cover letter; caso: 6 entrevistas/7 dias | [[coding-ai-fullstack]] |
| Reconstrução completa de candidatura | 4 prompts com ROLEs de recrutadores elite: resume XYZ + ATS optimization + McKinsey quantifier + cover letter Robert Half | [[your-ai-compass]] |
| Preparação para entrevista | 5 prompts encadeados: prever perguntas → respostas STAR → pontos fracos → mock brutal (score 0-10) → cheatsheet 60s | [[roshan-krishna]] |
| Perguntas no final da entrevista | 11 perguntas estratégicas que o candidato faz ao entrevistador: expectativas de sucesso, cultura real, "Do you have any doubts about me?" | [[mike]] |
| Score de compatibilidade (fase 0) | Claude + Web search + currículo → score 0-100 por vaga → Regra dos 75%: só aplicar se ≥ 75 (ATS filtra keywords antes do humano ver) | [[think-entrepreneurs]] |
| Pipeline completo 7 fases | Currículo ATS → LinkedIn 3 audiências → Plano 7 dias → Cold outreach <75 palavras para hiring manager → Cover letter 180 palavras → Entrevista → Follow-up com constraint de tom emocional | [[hollyfield-la]] |
| Auto-candidatura em massa (500 vagas) | Upload currículo → 20 cargos + ATS keywords → modelo-mestre XYZ → agente scrapa LinkedIn+Lensa → planilha com scores → auto-aplica às top 500 personalizando por JD | [[rafa-grandi]] |
| Redesenho estratégico | 4 prompts Tim Ferriss: vantagem injusta, DEAL, freedom ratio, 10 anos | [[god-of-prompt]] |
| Monetização imediata | 4 prompts para ganhar $1k em 30 dias com skills existentes | [[sabrina-ramonov]] · confirmado por [[allessandra-sinisgalli]] |
| Monetização com templates | 5 prompts-template `[insert X]`: freelance do cargo atual, plano 30 dias $10K, desafio 7 dias, day rate $1K/dia, serviço $10K/mês | [[laura-anderson]] |
| Certificação formal | Claude Certified Architect (grátis, proctored, valorizado pela Deloitte) | [[bashiri]] |
| Filosofia de riqueza | 6 prompts Naval Ravikant — texto completo de 5 prompts nomeados (Excavator, Auditor, Brand Architect, Productize, Judgment); 3ª variação confirmando o framework | [[god-of-prompt]] · [[simplifying-ai]] · [[ai-fied]] |

---

### Cluster 7: Segurança Digital com IA
**Conceito central:** [[segurança-com-ia]]

- **Dimensão 1 — Desenvolvimento preventivo**: 5 fundamentos design-time para apps com Claude Code: API keys no servidor, RLS no Supabase, lógica sensível no back-end, rate limiting e webhooks assinados ([[lucas-garcia-pit]])
- **Dimensão 2 — Privacidade/OSINT**: 14 ferramentas documentadas em 3 fontes BR: ZoomEye, HIBP, Namecheck, Pic2Map, EPA, Exploding Database ([[gustavo-melo]] post 1) + Sherlock, Maltego, SpiderFoot, Shodan, Google Dorking ([[sidney-rodrigo]]) + Webmail e My7 — investigação de pessoa física ([[gustavo-melo]] post 2)
- **Dimensão 3 — Empresarial**: Shadow AI (70-80% usam ferramentas não aprovadas), segurança como enabler front-loaded, pipeline PII scrubbing como moat ([[stanford-digital-economy-lab]])
- **Dimensão 4 — Vibecoding pré-deploy**: prompt de 6 blocos que instrui o agente a auditar o codebase como engenheiro sênior de segurança ($15k em valor); conceito de **attack chains** (3 vulns "low" = 1 "critical") ([[artificial-intelligence-business]] / @thewizeai)
- **Dimensão 5 — Remoção ativa de pegada digital**: guia de 7 passos para apagar 99,8% da exposição online — data brokers (Spokeo, Whitepages, BeenVerified), Google removal request, contas esquecidas via Gmail, HaveIBeenPwned, desativar rastreamento Google, posts antigos (TweetDelete/Redact) e prevenção futura com SimpleLogin e Brave/Firefox ([[ai-technology]])
- **Dimensão 6 — Checklist jurídico-técnica pré-lançamento** (NOVO): "vibe coders are getting sued" — checklist ordenada de 6 itens obrigatórios antes de abrir para usuários reais, curada de 60+ MVPs de agência. GDPR/CCPA desde o 1º dado coletado; RLS (#1 miss — qualquer um abre o DevTools e lê o banco); failure-path testing; security headers + OWASP; server-side validation ("Zod on client is UX, not security"). A **sequência importa**: escalar marketing antes de completar a checklist amplifica o risco e o passivo jurídico ([[today-in-ai]] / @PrajwalTomar_)
- **Dimensão 7 — Segurança do front-end (client-side)** (NOVO): [[gustavo-sextaro]] (@Gustavo Sextaro / MVP Ao SaaS) documenta 5 práticas client-side que vibecoding ignora: (1) nunca prefixo `NEXT_PUBLIC_`/`VITE_` em chaves de acesso — vai pro bundle JS; (2) Source maps desativados em produção; (3) LocalStorage proibido para tokens e PII; (4) cookies de auth com HTTP-only + Secure; (5) Session Storage limpo ao fechar aba + CORS/CSP configurados. Complemento direto da Dimensão 1 ([[lucas-garcia-pit]]): juntos formam o par back-end + front-end de segurança para SaaS construído com LLMs.
- **Tese unificada**: aceleração (LLMs no dev, internet nos dados, mandato corporativo) cria exposições invisíveis que exigem intenção ativa para serem corrigidas — em 7 escalas diferentes

---

### Cluster 4: Negócios e Estratégia com IA
**Conceito central:** [[estratégia-de-negócios-com-ia]]

- 5 prompts para validar idea de startup com framework Paul Graham: pressure test → problema real → concorrentes → primeiros 10 clientes → MVP em 2 semanas ([[harry]])
- 7 prompts para análise de mercado, oferta e escalonamento ([[evolving-ai]], [[business-bulls]])
- Playbook "low-hanging fruit": Reddit hand-to-hand combat (primeiros 100 clientes) → Programmatic SEO ($3M+ ARR, 150K+ usuários, $250K/mês) — ([[starter-story]], case Joseph)
- Branding completo em 2h com 120+ agentes ([[rafael-brandao]])
- SEO na primeira página do Google com 3 arquivos de texto ([[brycen-wood]])
- SEO data-driven: Google Search Console + Claude para priorizar palavras-chave "quase ranqueando" e otimizar conteúdo existente sem criar nova página — workflow que agências cobram R$5K, feito em minutos ([[daniel-socrates]])
- **Guia oficial Google**: AI Overviews e AI Mode usam RAG + query fan-out sobre o mesmo ranking tradicional — não existe algoritmo separado de IA. Mythbusting oficial: `llms.txt`, fragmentação de conteúdo e reescrita para IA **não são necessários**. ⚠️ Contradição com [[brycen-wood]] que recomenda `llms.txt` como chave para SEO na era IA ([[ai-researches-ai]])
- **Engenharia reversa do concorrente #1 (NOVO)**: [[matt-diamante]] documenta 4ª abordagem de SEO — pipeline de 7 passos que inverte a lógica: em vez de otimizar o seu site às cegas, audita primeiro o #1 ranqueado com pageaudit.com, analisa os resultados no ChatGPT ("This is my competitor. They rank for [keyword]. Analyze this."), depois audita o próprio site e pergunta ao ChatGPT o que falta para superá-lo. Abordagem agnóstica de plataforma de IA (usa ChatGPT como motor de análise). Complementa as 3 abordagens anteriores: Brycen Wood (técnica), Daniel Sócrates (dados GSC), guia oficial Google (conteúdo de qualidade). Conceito: [[seo-com-ia]] (source_count 3→4)
- 5 modelos nativos de IA (eBook, YouTube narrado, newsletter, curso online, agente WhatsApp como AIaaS) ([[bruno-wambier]])
- Mini web app focado + Instagram como canal único ([[luna-vega]])
- AI Agency (Dan Martell, Liam Ottley) — agência automatiza outras empresas ([[paul-hilse]])
- Stack de 5 skills open-source para founder solo: Meta Ads + Position Me + LinkedIn Post Generator + Reddit ICP Monitor + Google Trends SEO ([[paras-madan]])
- GMB Optimization Agency: stack completo Google Maps → Claude → [[lovable]] → Outreach → [[quepo]] (95% automatizado) — $12K/mês em 6 meses. Sweet spot: 5+ anos, <80 reviews, sem site, 3.9+ ⭐. Argumento de ROI: top 5 captura 60% dos cliques = $4–6K em PPC → proposta a $500/mês ([[derek-gray]])
- AI Sales Agency: 3 agentes (AI SDR + Sales Call Analyzer + AI Consultant) cobrem todo o funil — do outreach ao contrato fechado — sem código. $3K/cliente vs $30–50K economizados/ano ([[jordan-lee]])
- Playbook operacional completo de AI Agency: 7 prompts de [[jordan-lee]] (via [[your-ai-compass]]) — Niche Domination → Offer Builder ($2K/$5K/$10K) → Cold Email Machine → Objection Destroyer → Onboarding Playbook → Upsell Identifier → CEO Weekly Report
- One-Person Business (Dan Koe model): 5 prompts — ideia → oferta-transformação → sistema de conteúdo → vendas autônomas → escalar sem contratar. Case: $6M, 0 funcionários, 4h/dia ([[ai-fied]] via [[dan-koe]])
- Repos open-source como substitutos de softwares de cinco dígitos: FinceptTerminal ($24K/ano → grátis), Open-Gen-AI ($100+/mês → grátis), Claude Ads ($2K/cliente → $1,5K de receita via revenda). O ângulo não é "ferramenta para operar negócio", mas "substituir a linha de despesa e embolsar a diferença" ([[bestapps-ai]])
- **Amazon FBA com IA**: 5 prompts para lançar produto físico na Amazon — único arquétipo de e-commerce físico do wiki. Produto → fabricante → marca → listing SEO → plano de lançamento. Amazon FBA cuida de toda a logística. Exemplo documentado: Cleaning Gel Tablets, marca Dissolv, margem 28%, $10K/mês em 7–9 meses ([[shimin-mohammadi]])
- **3ª confirmação — repos como modelo de monetização**: [[growai]] confirma o ecossistema de repos open-source com enquadramento distinto: "$10K/mês com ferramentas gratuitas do GitHub". Detalhe novo: Claude Ads como auditoria de anúncios por $1.500/cliente; Hyperframes como produção de vídeo automatizada para agentes IA. 3 fontes independentes (paras-madan, bestapps-ai, growai) = padrão consolidado no wiki
- **4ª perspectiva sobre repos — white-label SaaS**: [[harish-bhatt]] documenta o ângulo de "tornar-se o provedor de SaaS" via fork de repos estabelecidos — Cal.com ($5M ARR), Ghost (100% margem), [[n8n]] ($14M captados), Supabase ($116M captados). Não é usar a ferramenta, é revender o acesso. Primeira aparição de [[n8n]] no wiki como alternativa open-source ao Zapier para montar automação agency
- **4ª perspectiva sobre repos confirmada por fonte independente (NOVO)**: [[today-in-ai]] (aitickerdaily/curatedai.net) publica os mesmos 10 repos do ângulo white-label SaaS com nichos verticais explícitos — Cal.com para dentistas/advogados ($200/mês), Plausible para agências ($50/mês), Penpot para agências com restrição de cloud. Fonte totalmente independente de [[harish-bhatt]]: padrão consolidado com múltiplas confirmações
- **5ª perspectiva sobre repos — custo zero pessoal/dev**: segundo post de [[harish-bhatt]] enquadra repos como eliminadores de assinaturas SaaS pessoais — [[ollama]] ($0 vs OpenAI API ~$500/mês), [[whisper]] ($0 vs Otter.ai $20/mês), [[n8n]] ($0 vs Zapier Pro $600/mês). Framing "destroem $50B em receita corporativa". Novidade: [[ollama]] como **primeira entrada de IA local no wiki** — LLMs GPT-4 class offline, privacidade por design; [[whisper]] como modelo de transcrição open-source da OpenAI
- **Solo Founder com Managed Agents** (NOVO): [[artificial-intelligence-business]] / @thewizeai documenta playbook de 7 passos sem código para $10K/mês com Claude Managed Agents — 20 agentes em paralelo (recorde do wiki), MCP como camada de conexão ao stack da empresa, stack encadeada de 3 agentes como produto. Contexto: aposta de Dario Amodei ($1B one-person company até fim de 2026)
- **Tier matrix de nichos para AI agents**: [[derek-gray]] classifica 6 setores de serviços locais por potencial de ROI — Solar (God-Tier) e Window Replacement (S-Tier) são top porque o CAC já é alto ($5K+), treinando os clientes a pagar por aquisição. Gyms (F-Tier) é o primeiro exemplo no wiki de nicho que *parece* óbvio para Maps SEO mas onde o vetor de decisão é social (amigos), não busca. Setup mínimo documentado: $55/mês em software
- **IA local como infraestrutura de custo zero** (NOVO): [[hasan-toor]] documenta guia de 7 passos para rodar modelos open-source (Qwen3, DeepSeek-R1) offline em <20 minutos com [[ollama]] ou [[lm-studio]]. Habilitador técnico: quantização Q4_K_M (140GB → 40GB, qualidade quase idêntica). API OpenAI-compatível em `http://localhost:11434` permite que qualquer pipeline existente aponte para a máquina local sem mudança de código. Conceito central: [[ia-local]]
- **AI Side-Hustle com Ferramentas Pré-construídas** (NOVO): [[bruno-souza]] documenta sistema de 5 passos para cobrar $1–3K/mês de negócios locais implementando ferramentas SaaS de IA existentes (Jasper, Smartlead, Reclaim, Claid) — sem código. Diferencial do Step 4: LLM simula o dono do negócio-alvo para identificar doras repetitivas antes da ligação de vendas — primeiro uso documentado de LLM como *empathy mapping de prospect* no wiki. ⚠️ Contradição com [[derek-gray]]: Gyms são recomendados aqui mas F-Tier para Maps SEO — a diferença é o serviço (automação interna vs. ranqueamento no Google)
- **Postiz: infraestrutura open-source de distribuição de conteúdo para agentes** (NOVO): [[ask-gpts]] documenta [[postiz]] como a primeira ferramenta de gestão de mídias sociais self-hosted do wiki — suporta 30+ plataformas (X, LinkedIn, Instagram, TikTok, Threads, Reddit, YouTube, Discord, Bluesky) com suporte nativo a Agent CLI, Public API, [[n8n]] e Claude. Modelo futuro documentado: pipeline multi-agente onde um agente escreve, outro agenda, outro analisa performance, outro otimiza. Extensão do padrão "self-host your own AI stack" — terceira grande categoria de SaaS substituída (após [[n8n]] e [[ollama]])
- **Playbook YC para Startups AI-Native (NOVO)**: [[diana-hu]] ([[y-combinator]]) publica 8 princípios para founders — IA como OS, closed loops, zero middleware humano, token-max, early-stage advantage. Arquétipo "AI founder" (per [[jack-dorsey]]) como terceiro tipo de funcionário. ⚡ Contraste com [[adoção-empresarial-de-ia]]: o Stanford DEL estuda como superar resistências em grandes orgs; o YC elimina as estruturas que as geram já na fundação ([[founded-ceo]])
- **YC Request for Startups 2026 — Mapa de setores com alto potencial (NOVO)**: [[business-bulls]] sintetiza a lista de 15 ideias de startup que o [[y-combinator]] quer financiar em 2026 — de IA para agricultura e medicina personalizada a defesa antidrone e chips para espaço. Complementa o playbook operacional de [[diana-hu]] (como construir) com o mapa de onde construir. "Empresas de Serviços Nativos de IA" materializa o arquétipo AI-native mais radical: IA como modelo operacional completo, não ferramenta. ([[2026-05-29_business-bulls-ai-yc-setores-2026]])
- **Founder Thinking Mode — Custom Instructions como co-fundador permanente (NOVO)**: [[prakash-kumar]] (@startup.snack) documenta um modo persistente instalado nas Custom Instructions do Claude que elimina respostas genéricas e força aconselhamento direto de operador experiente. Distinção de todos os prompts de estratégia anteriores: o ROLE não é especificado por prompt, mas instalado uma vez — toda conversa subsequente herda o contexto de "founder que já construiu e saiu de empresas". A abertura obrigatória "Here's what I'd actually do." é uma constraint de comprometimento que elimina hedging. 5 casos de uso cobrem os pontos críticos do early-stage founder: stress test, gap competitivo, kill the spiral (decisão paralisada), receita oculta e contratação
- **5ª fonte de Derek Gray — rebrand para dupla e hype de "GPT-6 Astra" (NOVO)**: [[derek-gray]] rebranda para "Derek & Dakota Gray | Digital Real Estate" e usa hype em torno de um modelo hipotético ("GPT-6 Astra") com anedotas não verificáveis (bug bounty $200, campanha de UGC com 2,6B views) como isca antes do pivot para a oferta real de sempre — GMB ranking, agora $500–$800/mês, $52.670/mês em 7 meses, 129 clientes. ⚠️ Nome de modelo não documentado publicamente; progressão de receita não auditável entre as 5 fontes do mesmo criador ([[2026-09-11_derek-dakota-gray-gpt6-astra]])

---

### Cluster 5: Aprendizado e Recursos sobre IA
**Conceito central:** [[aprendizado-com-ia]]

- 6 prompts para Claude funcionar como tutor pessoal ([[evolving-ai]])
- 5 cursos gratuitos no YouTube para dominar Claude Code ([[usama-akram]])
- 7 YouTubers com ângulos distintos (business, no-code, estratégia, ferramentas, escala, economia, AI agency) ([[paul-hilse]])

---

### Cluster 6: Produto com IA (emergente)
**Conceito central:** [[claude-skills]]

- 6 Claude Skills para Product Managers: Feature Forge, Spec Miner, The Fool, Architecture Designer, API Designer, Microservice Architect ([[aashish-pahwa]])
- Marketplace [[smithery]] com 128k+ skills — ecossistema já em escala
- Skills formalizam o padrão de "palavra-gatilho" iniciado por [[adriano-couto]]

---

### Cluster 8: Adoção Empresarial de IA (NOVO via Stanford)
**Conceito central:** [[adoção-empresarial-de-ia]]

Primeira fonte empírica em larga escala no wiki: [[stanford-digital-economy-lab]] estudou 51 implementações bem-sucedidas em 41 organizações, 7 países, 5 regiões ([[2026-04-01_enterprise-ai-playbook-stanford]]).

| Achado | Dado |
|---|---|
| Custos invisíveis | **77%** dos desafios são change management, dado, processo (não tecnologia) |
| Falha como pré-requisito | **61%** dos sucessos tiveram falha anterior; 100% dos sponsors continuaram através da falha |
| Sponsorship | Active Steering em **58%**, Strategic Integration (OKR + bônus) em **29%** — único caminho para transformação organization-wide |
| Resistência | Staff functions (Legal/HR/Risk/Compliance) em **35%** > end-users **23%** |
| Headcount | **45%** reduzem; 55% redeployment, hiring avoided ou sem mudança |
| Agentic | **20%** dos casos; **71%** ganho mediano vs 40% high-automation |
| Dado | **47%** explicitamente descrevem dado proprietário como moat |
| Modelo | **42%** commodity (rotineiras 71% commodity; advanced 18%) |
| Segurança | Em todos os 12 casos analisados: bloqueia inicialmente, **habilita depois** |

Sub-conceitos derivados:
- [[mudança-organizacional-com-ia]] — change management como 35% da resistência
- [[dados-como-moat]] — 47% citam dado proprietário; "save everything"
- [[escolha-de-modelo-fundacional]] — 42% commodity; multi-model + abstraction layer
- [[produtividade-e-emprego-com-ia]] — 45% reduzem; canários: workers 22-25 expostos -16%

Síntese: [[instagram-vs-pesquisa-empirica-ia]] — comparação dos dois ângulos do wiki

---

### Cluster 9: Finanças e Investimentos com IA (NOVO)
**Conceito central:** [[finanças-com-ia]]

Primeiro domínio de finanças no wiki — técnica de usar instituições financeiras de elite como ROLE em prompts de análise:

| # | ROLE | Análise |
|---|---|---|
| 1 | Goldman Sachs | Stock Screener multi-critério (P/L, crescimento, bull/bear, nota de risco) |
| 2 | Morgan Stanley | DCF completo com WACC, valor terminal e tabela de sensibilidade |
| 3 | Bridgewater | Risk report com stress test, tail risk e hedges recomendados |
| 4 | JPMorgan | Pre-earnings brief com histórico beat/miss e movimento de opções |
| 5 | BlackRock | Portfólio multi-asset com policy statement e regras de rebalanceamento |
| 6 | Citadel | Análise técnica quantitativa (MMAs, RSI, MACD, Fibonacci, plano de trade) |
| 7 | Harvard Endowment | Carteira de dividendos com simulação DRIP 10 anos |
| 8 | Bain | Análise competitiva setorial com SWOT das 2 líderes e catalisadores 12 meses |

Fonte: ([[faria-lima-elevator]])

**3º ângulo:** Pipeline sequencial de screening para seleção de ações de swing trade — 3 prompts em funil (tema → 25 candidatos → top 3 deep dive) em 5 minutos. **Limitação explícita:** IA não substitui leitura de gráfico no timing de entrada. Case: $129K/ano com full-time job, AMD e Palantir como exemplos. ([[bert-no-chase]])

**4º ângulo:** Análise DIY de ações com analista genérico — template ROLE/TASK/STEPS/RULES/OUTPUT com saída estruturada: modelo de negócios → saúde financeira → moat → valuation → bear/bull case → recomendação. Distinto dos ângulos anteriores: sem nomear instituição (vs. [[faria-lima-elevator]]), sem funil de triagem (vs. [[bert-no-chase]]). Mesmo carousel introduz **1º prompt de planejamento fiscal do wiki**: Tax Strategist com checklist de deduções, cenários fiscais e comparação CPA vs. software. ([[ai-fied]])

**5º ângulo:** Pipeline sequencial completo — 10 prompts em ordem replicando o workflow inteiro de analistas institucionais de Wall Street. Alternativa gratuita ao Bloomberg Terminal ($24K/ano): Kickoff Report → Earnings Analysis → Bull/Bear Debate → Forensic Accounting → Valuation Framework → Company Comparison → Investor Summary → Stress Test → Big Business vs Big Stock. **Novidade estrutural**: sequência como metodologia (order > isolation); Forensic Accounting como ângulo inédito no wiki (stock-based comp, contabilidade agressiva, red flags pré-compra); stress test com atribuição de probabilidades aos cenários. ([[artificial-intelligence-business]] / @thewizeai)

**6º ângulo (NOVO):** Claude como **gestor de portfólio autônomo com dinheiro real** ($50.000, sem supervisão humana). Pipeline de 5 etapas: triagem de 1.000 ações → 30 agentes IA debatendo bull vs bear → price targets ponderados por probabilidade → portfólio de 15 ações → rebalanceamento automático na corretora. [[autopilot]] permite espelhar os trades na conta do usuário sem código ou decisão própria. **Distinção fundamental**: é o único ângulo do wiki onde a IA não só analisa, mas *decide e executa*. ([[roman-khaneichuk]])

---

## Mapa de entidades

**Ferramentas e plataformas**: [[claude-code]] · [[claude-skills]] · [[smithery]] · [[apify]] · [[api-file]] · [[markitdown]] · [[linkedin]] · [[google-maps]] · [[career-ops]] · [[graphify]] · [[obsidian]] · [[vibe-prospecting]] · [[simplifying-ai]] · [[context7]] · [[tradingagents]] · [[ruflo]] · [[lovable]] · [[quepo]] · [[n8n]] · [[autopilot]] · [[ollama]] · [[whisper]] · [[lm-studio]] · [[postiz]] · [[librechat]] · [[shadcn-ui]] · [[10x-app-builder]] · [[21st-dev]] · [[watermelon-ui]] · [[motion-primitives]] · [[menace]] · [[hyke]]

**Agregadores de conteúdo**: [[ai-developer-js]] · [[artificial-intelligence-ai]] · [[ask-gpts]] · [[bestapps-ai]] (3 fontes) · [[beyond-intelligence]] · [[founded-ceo]] · [[growai]] · [[ai-researches-ai]] · [[stics-ai]] · [[today-in-ai]] (2 fontes)

**Instituições / Aceleradoras**: [[stanford-digital-economy-lab]] · [[y-combinator]]

**Referências externas**: [[paul-graham]] · [[naval-ravikant]] · [[dan-koe]] · [[erik-brynjolfsson]] · [[alvin-wang-graylin]] · [[elisa-pereira]] · [[alex-hormozi]] · [[jack-dorsey]] · [[diana-hu]] · [[tim-ferriss]]

**Conceitos de segurança**: [[segurança-com-ia]]

**Pessoas (BR)**: [[lucas-garcia-pit]] · [[hudson-brendon]] · [[bruno-souza]] · [[rafael-brandao]] · [[flavio-rafael]] · [[rony-meisler]] · [[bruno-wambier]] · [[adriano-couto]] · [[eduardo-santos]] · [[castilho]] · [[gustavo-melo]] · [[sidney-rodrigo]] · [[faria-lima-elevator]] · [[allessandra-sinisgalli]] · [[daniel-socrates]] · [[gustavo-sextaro]] · [[rafa-grandi]] · [[pedro-mallet]]

**Pessoas (Internacional)**: [[evolving-ai]] · [[god-of-prompt]] · [[bashiri]] · [[sabrina-ramonov]] · [[ross-fledderjohn]] · [[michael-kocher]] · [[brandon-lew]] · [[usama-akram]] · [[brycen-wood]] · [[business-bulls]] · [[aashish-pahwa]] · [[luna-vega]] · [[paul-hilse]] · [[marc-cleroux]] · [[andrej-karpathy]] · [[alex-finn]] · [[nate-herk]] · [[pablo-in-public]] · [[sanskaar-singh]] · [[arshman-khalid]] · [[paras-madan]] · [[harry]] · [[yik-chan]] · [[ai-fied]] · [[ai-updater]] · [[manthan-patel]] · [[arising-ai]] · [[starter-story]] · [[coding-ai-fullstack]] · [[derek-gray]] · [[jordan-lee]] · [[your-ai-compass]] · [[bert-no-chase]] · [[duncan-rogoff]] · [[ai-technology]] · [[shimin-mohammadi]] · [[harish-bhatt]] · [[roman-khaneichuk]] · [[hasan-toor]] · [[roshan-krishna]] · [[prakash-kumar]] · [[cooper-simson]] · [[joaquin-fernandez]] · [[think-gpt]] · [[aleeshh]]

**Referências de produto Anthropic**: [[boris-cherny]]

---

## Padrões emergentes

- **Claude como orquestrador**: em todas as fontes, Claude/Claude Code é o centro — não apenas chatbot, mas agente que integra ferramentas externas
- **Carreira com IA é tema central**: 7 das 21 fontes abordam diretamente carreira, LinkedIn ou renda — é o segundo maior cluster
- **Combinação de skills > skill isolada**: padrão recorrente em múltiplas fontes independentes
- **Ação antes de planejamento**: "stop planning, start selling" / "just go build it" — mensagem anti-procrastinação dominante
- **Tokens como recurso escasso**: quatro fontes abordam → preocupação consolidada; [[nate-herk]] documenta que custo é exponencial e que o 1M token window convida desperdício
- **Context rot como risco subestimado**: além de custo, longas sessões degradam *qualidade* — acurácia de recuperação cai 14pp de 256k→1M tokens ([[nate-herk]])
- **Conteúdo duplicado confirmado**: prompts de estratégia de negócios aparecem idênticos em [[evolving-ai]] e [[business-bulls]] — sinal de que são referência consolidada
- **Palavras-gatilho como novo padrão**: [[adriano-couto]] introduz MECE/5 Whys/Invert/ELI5/Artefato como ativadores semânticos — uma palavra muda o pipeline de resposta do Claude, sem precisar explicar o framework
- **Skills formalizam os gatilhos**: [[aashish-pahwa]] + [[smithery]] mostram ecossistema de ~128k Claude Skills — a palavra-gatilho artesanal virou pacote distribuível
- **Ecossistema de skills exige tooling próprio**: `find-skills` (Vercel Labs) é uma meta-skill que busca entre todas as outras por linguagem natural — sinal de que o ecossistema atingiu escala de descoberta ([[pablo-in-public]])
- **Mental Models como ativadores semânticos**: Steelman, Rubber Duck, SCAMPER, Force Multiplier, Red Team e Devil's Advocate funcionam como palavras-gatilho de segunda geração — nomes de frameworks de raciocínio que o modelo já conhece e executa com uma palavra ([[castilho]])
- **Arquétipos de negócio se multiplicando**: já mapeamos 7 — consultoria estratégica, infoprodutos nativos, mini web app + Instagram, AI Agency, stack de skills para founder solo, bootstrap SaaS + distribuição sequencial e GMB Optimization Agency ([[paras-madan]], [[derek-gray]]). Nenhum é "IA só como ferramenta" — todos são **produtos/serviços nascidos da IA**
- **Google Maps como mercado duplo**: [[derek-gray]] documenta o segundo papel do Maps no wiki — além de fonte de leads para prospecção B2B (métodos 1–4), o Maps é o *canal de entrega e prospecção simultânea* para agências de SEO local. Negócios rankeados #6–20 são o mercado-alvo; 8 prompts cobrem todo o ciclo operacional
- **Skills como equipe virtual distribuível**: [[paras-madan]] expande o padrão de [[aashish-pahwa]] (skills para PMs) para canais de crescimento — o founder substitui media buyer, CRO consultant, copywriter, community manager e SEO analyst com 5 skills open-source
- **Claude Code como agente autônomo**: Auto Mode + Frontload + Notificações mudam o paradigma de "babysitting" (aprovação constante) para "delegação real" — o agente trabalha horas sem supervisão ([[alex-finn]])
- **Segurança como ponto cego do desenvolvimento com IA**: Claude Code acelera tanto o desenvolvimento que devs pulam fundamentos clássicos de back-end (RLS, rate limit, server-side secrets) — [[lucas-garcia-pit]] documenta os 5 mais críticos
- **OSINT como alfabetização digital**: a internet expõe muito mais dados pessoais do que as pessoas percebem — duas fontes BR independentes documentam 12 ferramentas para auditar exposição: [[gustavo-melo]] (7 ferramentas para uso pessoal defensivo) e [[sidney-rodrigo]] (5 ferramentas do arsenal de analistas profissionais — Sherlock, Maltego, SpiderFoot, Shodan, Google Dorking). Convergência em duas categorias: scanners de dispositivos (ZoomEye ≈ Shodan) e Google Dorks (Exploding Database ≈ Google Dorking)
- **Validação como etapa anterior à estratégia**: o framework [[paul-graham]] (via [[harry]]) documenta a camada pré-estratégia — testar ideia antes de qualquer planejamento de mercado; complementa os 7 prompts de [[evolving-ai]] / [[business-bulls]] que começam depois que o produto existe
- **Claude tem dois modos de usuário documentados**: "usuário conversacional" (Daily Efficiency sem CLI, sem API — emails, PDFs, tone) e "usuário técnico" (Claude Code com CLAUDE.md, sub-agentes, slash commands); [[yik-chan]] é a primeira fonte a catalogar os 25 usos de nível básico de forma sistemática
- **Brand Voice Document em Projects como padrão de persistência de estilo**: salvar tom/palavras proibidas/regras de escrita no Projects elimina repetição de briefing — evolução da lógica do CLAUDE.md para contextos de conteúdo (não só código)
- **Wealth Protocol como template viral**: dois criadores distintos ([[god-of-prompt]] e [[simplifying-ai]]) publicam o mesmo "Wealth Protocol" baseado em [[naval-ravikant]] — sinal de que é um framework circulando como template na comunidade, não conteúdo original; a segunda fonte ([[2026-04-18_simplifying-ai-wealth-protocol-naval]]) revelou o texto completo dos 5 prompts nomeados
- **Tecnologia não é o gargalo (dado empírico)**: 51 cases empresariais bem-sucedidos confirmam que **77% dos desafios são não-técnicos** — change management, dado, processo. Para **42% dos casos o modelo é commodity**. A vantagem competitiva durável está na **camada de orquestração + dado proprietário**, não na escolha do LLM ([[stanford-digital-economy-lab]])
- **Custo invisível como ponto cego do Instagram**: nenhuma fonte de criadores enxerga que 80% do trabalho de IA empresarial é não-técnico (Legal, HR, Risk, Compliance, redesenho de processos). [[stanford-digital-economy-lab]] preenche essa lacuna com 51 cases — comparação completa em [[instagram-vs-pesquisa-empirica-ia]]
- **Claude Managed Agents como plataforma de infraestrutura**: a Anthropic lançou runtime hospedado para agentes com estado (Agent + Environment + Session + Events) — elimina setup manual de orquestração e oferece observabilidade nativa via Console; o caso de uso demonstrado (CSV → relatório HTML interativo) é o template canônico de agente de análise de dados ([[ai-updater]])
- **Shadow AI em escala industrial**: fabricante de semiconductors com 1.500-1.600 ferramentas IA não-aprovadas em uso simultâneo antes de plataforma oficial — primeira evidência empírica no wiki da magnitude do uso "informal" de IA dentro de empresas
- **Canários no mercado de trabalho**: workers 22-25 em ocupações expostas a IA já têm queda relativa de 16% em emprego (devs jovens: -20%) — caveat crítico ao otimismo dos criadores de Instagram sobre redeployment automático
- **Modelos chineses open-source dominando o stack agêntico**: Qwen, Kimi, Minimax, GLM = 4 dos top-5 no OpenRouter por volume de tokens em fev/2026, puxados por agentic workloads — invisível na conversa anglófona até agora
- **CLAUDE.md como sistema de autonomia, não só de configuração**: [[boris-cherny]] (Anthropic) documenta que o CLAUDE.md pode codificar meta-comportamentos de agente — plan mode obrigatório, sub-agentes para contexto limpo, ciclo de autoaperfeiçoamento, bug fixing autônomo e princípios Simplicity/No Laziness/Minimal Impact; complementa e fundamenta os hacks táticos de [[sal-shirgaleev]], [[alex-finn]] e [[nate-herk]]
- **Finanças como novo domínio do wiki**: [[faria-lima-elevator]] documenta o primeiro conteúdo de investimentos — técnica de usar nomes de instituições financeiras de elite (Goldman Sachs, Bridgewater, BlackRock) como ROLE em prompts. Estende o padrão ROLE/TASK/STEPS/RULES/OUTPUT de *pessoas* para *firmas*: o modelo carrega as metodologias publicadas por essas casas como conhecimento semântico, e nomeá-las é suficiente para convocar o framework completo sem descrever o método
- **Bem-estar como novo domínio do wiki**: [[arising-ai]] documenta o primeiro conteúdo de fitness — 7 prompts parametrizados substituem um personal trainer de $200/sessão. O padrão central é "inputs de anamnese → outputs de protocolo profissional": o LLM já internalizou décadas de literatura de fitness, e campos `[age]`, `[goal]`, `[equipment]` são suficientes para convocar um programa de nível profissional. A lógica escala para nutrição, planejamento financeiro pessoal e outros domínios de alto custo ([[bem-estar-com-ia]])
- **Reddit + Programmatic SEO como playbook replicável de distribuição**: [[starter-story]] confirma (case Joseph, $3M+ ARR) que a sequência "hand-to-hand combat no Reddit → programmatic SEO" é um caminho bootstrap provado. Complementa os dados do wiki sobre [[brycen-wood]] (SEO técnico) e [[paras-madan]] (Reddit ICP Monitor Skill): as três fontes convergem em Reddit e SEO programático como canais de menor resistência para SaaS
- **Busca de emprego com IA tem três níveis documentados**: (1) nível de entrada — Claude.ai direto, sem setup, currículo por vaga em minutos ([[coding-ai-fullstack]]); (2) nível intermediário — Career Ops terminal, 700+ vagas avaliadas em script ([[career-ops]]); (3) nível avançado — plugin + Apify LinkedIn, pipeline end-to-end até negociação salarial ([[arshman-khalid]]). O mesmo objetivo, três profundidades técnicas diferentes — o nível de entrada já entrega resultado concreto
- **Agent teams vs sub-agentes — distinção formalizada**: sub-agentes rodam em paralelo mas não se comunicam; agent teams compartilham task list, comunicam entre si e podem atribuir trabalho uns aos outros. Git worktrees complementam: isolam por branch (filesystem), enquanto sub-agentes isolam por contexto (tokens). [[nate-herk]] é o primeiro criador do wiki a documentar essa taxonomia completa
- **Ultra think como budget máximo de raciocínio**: digitar `ultra think` no prompt aloca ~32.000 tokens de thinking antes de qualquer resposta — modo reservado para decisões de arquitetura, debugging profundo e refatorações sistêmicas. Complementa o Adaptive Thinking ([[alex-finn]]) e o `/effort` ([[boris-cherny]]): são três eixos de controle de profundidade independentes
- **Permissões explícitas como alternativa responsável ao modo perigoso**: configurar allow list + deny list (deny tem prioridade) produz a mesma velocidade do `--dangerously-skip-permissions` sem o risco. [[nate-herk]] documenta que a maioria dos criadores (inclusive ele) promoveu o modo perigoso sem apresentar essa alternativa
- **Pipeline agêntico de vendas como novo arquétipo**: [[jordan-lee]] documenta o primeiro sistema do wiki onde a IA cobre tanto a aquisição (AI SDR → qualificação → chamada agendada) quanto a entrega (Sales Call Analyzer → proposta). Arquétipos anteriores separavam essas funções — aqui o funil comercial inteiro é agêntico, operado sem código por quem "foca em relacionamentos"
- **Repositórios open-source como modelo de monetização direta**: [[paras-madan]] apresenta 6 repos onde o retorno é direto — cortar budget de anúncios, automatizar trading e extrair dados de sites protegidos. [[tradingagents]] (55.700 stars) introduz o padrão "debate entre agentes" como mecanismo de decisão: fundamentos + sentimento + técnica + risco discutem antes de agir. HKUDS/AI-Trader introduz `SKILL.md` como protocolo de integração de agentes em sistemas financeiros — ecos do CLAUDE.md de [[boris-cherny]] aplicados ao domínio de finanças
- **Templates com placeholders como padrão de democratização de prompts**: [[laura-anderson]] documenta o padrão mais explícito até aqui — todos os 5 prompts usam `[insert job title]`, `[list skills]`, `[insert background]` como portas de entrada. O usuário não precisa aprender prompt engineering; preenche campos e executa. O LLM faz 70–90% do trabalho operacional. Convergência com [[sabrina-ramonov]] (mesma intenção, formatos diferentes): ambas posicionam IA como parceiro de execução, não de planejamento.
- **"One-Person Business" como arquétipo mais restritivo do wiki**: [[dan-koe]] (via [[ai-fied]]) documenta negócio de $6M com zero funcionários e 4h/dia — a restrição de equipe é princípio de design, não limitação. O arquétipo é complementar aos demais: usa os mesmos LLMs, mas o objetivo explícito é "runs without you" — sistemas que operam sem presença ativa do criador. Convergência com [[naval-ravikant]] (produtize yourself) e [[tim-ferriss]] (Muse Business), agora com case empírico documentado e 5 prompts acionáveis
- **Playbook operacional vs. playbook agêntico — dois níveis da AI Agency**: [[jordan-lee]] tem agora dois documentos complementares no wiki: o primeiro ([[2026-04-15_jordan-lee-vendas-sistema-ia]]) descreve o pipeline agêntico de vendas (3 agentes cobrem todo o funil); o segundo ([[2026-04-30_your-ai-compass-7-prompts-agencia-ia]]) expõe o playbook operacional de 7 prompts — o que o operador humano executa para montar, vender e gerenciar a agência. Juntos formam o único registro completo do wiki de como construir e operar uma AI Agency end-to-end
- **Agent Development Kit — primeira arquitetura completa de infraestrutura de agente no wiki**: [[manthan-patel]] sistematiza 5 camadas — CLAUDE.md (constituição persistente), Skills (conhecimento modular sob demanda), Hooks (shell scripts determinísticos em 5 tipos de evento), Subagents (delegação com contexto isolado) e Plugins (pacotes npm para distribuição em equipe). Hooks são a novidade técnica: a camada que converte intenções do agente em regras obrigatórias executadas pelo sistema, sem participação da IA. Complementa e generaliza o CLAUDE.md de [[boris-cherny]] para o quadro completo de configuração + controle + distribuição
- **Convergência Brasil–EUA no framework de monetização de skills**: [[allessandra-sinisgalli]] reproduz os mesmos 4 prompts de [[sabrina-ramonov]] e documenta o comportamento real do Claude — o modelo faz perguntas de alinhamento antes de responder (95% de confiança em prática), indica [[alex-hormozi]] com justificativa específica e gera artefatos concretos em persona do mentor. Segundo caso confirmando o framework; reforça que "implementação > planejamento" como tese não é específica de uma criadora, mas um padrão convergente
- **Slash-command style activators como notação mnemônica para ativadores semânticos**: [[ai-developer-js]] documenta 13 pseudo-comandos com prefixo "/" (/godmode, /devil, /10x, /scout, /compare…) que funcionam como ativadores informais de modo no Claude. São variações com notação de barra dos mesmos ativadores semânticos já documentados ([[castilhoia]]) e ELI5 ([[adriano-couto]]). O valor é a mnemônica: o "/" torna o ativador visualmente distinto e fácil de lembrar; não são comandos nativos do Claude Code CLI
- **Repos open-source como corte de cinco dígitos — framing de substituição, não de ferramenta**: [[bestapps-ai]] reencadra o tema "repos para monetizar" (já presente em [[paras-madan]]): a pergunta não é "que ferramenta usar?" mas "quanto você economiza vs a alternativa paga?". FinceptTerminal = $24K/ano; Open-Gen-AI = $100+/mês; Claude Ads = $2K/cliente. O modelo de receita emerge automaticamente: entregar o setup como serviço e cobrar uma fração do custo substituído. Convergência temática: Claude Ads e Context Mode aparecem em ambos os posts — dois repos com múltiplas confirmações independentes
- **Taxonomia de 89 comandos como mapa mental de modos de uso**: [[beyond-intelligence]] publica referência mais ampla que os 13 pseudo-comandos de [[ai-developer-js]] — 89 entradas em 11 categorias funcionais. O valor não está nos itens individuais (o post não distingue comandos nativos CLI de pseudo-comandos informais), mas na **taxonomia** em si: Start & Create → Focus & Context → Think & Solve → Write & Edit → Organize & Structure → Code & Tech → Data & Analysis → Automate & Integrate → Personalize & Control → Learn & Research → Collaborate & Share. As 11 categorias mapeiam o espectro completo de intenções de uso do Claude — uma referência de orientação, não de execução
- **IA local elimina o custo de tokens — mais radical que redução**: [[hasan-toor]] documenta que a barreira técnica para rodar LLMs localmente colapsou. Em 20 minutos e 16GB de RAM, qualquer pessoa tem um modelo 7B–8B rodando com qualidade comparável ao Claude Pro ($20/mês) ou ao uso de API. A quantização Q4_K_M ([[ia-local]]) é o enabler: modelos que precisavam de data center cabem agora em hardware de consumidor. Todas as técnicas de [[otimização-de-tokens]] documentadas até aqui tratam de *reduzir* custo; IA local o *elimina*. O impacto no mapa de arquétipos de [[estratégia-de-negócios-com-ia]] é transversal: qualquer negócio baseado em API de LLM pode reconsiderar sua estrutura de custo
- **Pasta `.claude/` como sistema — distinção advisory vs. determinístico**: [[manthan-patel]] ancora as 5 camadas do Agent Development Kit em localizações físicas concretas e formula a distinção operacional mais importante para quem implementa: *"CLAUDE.md is advisory. hooks are deterministic."* O CLAUDE.md é consultado pelo modelo, que *pode* seguir; os hooks são scripts que o *sistema* executa sempre, sem decisão da IA. Regras que o desenvolvedor quer garantir devem estar em hooks, não em CLAUDE.md. Princípio de design: *"The folder structure IS the system"*
- **Screening de ações como caso-modelo de pipeline sequencial em domínio especializado**: [[bert-no-chase]] documenta o uso de 3 prompts encadeados (tema → universo → ranking → deep dive) para triagem de candidatos a swing trade em 5 minutos. O padrão sequencial já documentado em [[geração-de-leads-com-ia]] e em [[finanças-com-ia]] reaparece aqui com a mesma lógica: ampliar → filtrar → aprofundar. Novidade editorial: o autor reconhece explicitamente que IA não substitui análise técnica no timing — a IA faz a triagem fundamentalista; o humano decide *quando* entrar
- **Pipeline de reconstrução de candidatura com ROLEs de elite**: [[your-ai-compass]] documenta 4 prompts encadeados onde Claude assume personas sequenciais de recrutadores de alto nível — Google (triagem de currículo), ATS specialist (compatibilidade automática), McKinsey (quantificação de conquistas) e Robert Half (carta de apresentação). O padrão ROLE-como-instituição confirma-se no domínio de carreira: nomear organizações cujas metodologias o modelo internalizou (Google hiring bar, McKinsey achievement framework) é suficiente para convocar o framework completo sem descrever o método. O ATS Optimization Prompt é a contribuição técnica mais nova — nomear sistemas reais (Workday, Greenhouse, Lever) orienta o modelo para as restrições de parsing específicas de cada plataforma
- **Ruflo como camada de roteamento automático — a automação da escolha de modelo**: [[duncan-rogoff]] apresenta o primeiro registro no wiki de uma infraestrutura externa que automatiza a decisão de qual modelo usar por task (Técnica #3 do [[otimização-de-tokens]]). Diferente das abordagens manuais ([[nate-herk]], [[evolving-ai]]), o Ruflo inspeciona a complexidade do task e faz o roteamento sem intervenção do dev. Padrão novo: **a escolha de modelo deixou de ser decisão de prompt e passou a ser infraestrutura**
- **"Referência famosa como gancho" consolidado como padrão de conteúdo**: [[ai-fied]] confirma a terceira iteração — Munger junta-se a Naval Ravikant e Dan Koe como wrapper de autoridade para coleções de prompts ROLE/TASK/STEPS/RULES/OUTPUT. O conteúdo central são sempre os prompts; a figura histórica é o title card. Padrão emergente na comunidade de criadores de conteúdo de IA.
- **Planejamento fiscal como ponto cego do wiki**: primeiro prompt de tax strategy documentado ([[ai-fied]], Prompt 5 do carousel Munger) — revela que [[finanças-com-ia]] pode expandir de "análise de ações" para "planejamento financeiro pessoal" (impostos, deduções, CPA vs. software).
- **"Nunca mencione IA" como regra de outreach confirmada**: [[derek-gray]] documenta que 90% do outreach falha por mencionar Claude, IA, ou processo técnico. O cliente compra o resultado (mockup funcional, ranking no Maps), não a tecnologia. Padrão convergente com [[nate-herk]] ("vender outcomes, não workflows") e [[jordan-lee]] ("você entrega dinheiro grátis, fica com uma pequena parte") — três fontes independentes confirmam que a ocultação da IA no pitch é *estratégia*, não limitação
- **[[lovable]] entra no wiki como ferramenta de prototipagem para outreach**: primeiro registro de geração de landing page como parte do pipeline de prospecção local — o mockup ao vivo substitui o pitch de venda (o cliente vê a solução antes de qualquer conversa comercial)
- **[[quepo]] como modelo de "agente como serviço recorrente"**: primeiro agente de IA proprietário de um criador documentado no wiki — automatiza 95% do GBP Management, convertendo um serviço ativo em renda passiva recorrente. Padrão distinto do AIaaS de [[bruno-wambier]] (agente empacotado como produto) — aqui o agente opera nos bastidores sem que o cliente saiba
- **Remoção ativa como par complementar ao diagnóstico OSINT**: [[ai-technology]] fecha o ciclo da Dimensão 2 de [[segurança-com-ia]] — as fontes anteriores (OSINT, HaveIBeenPwned, Webmail/My7) ensinavam a *descobrir* a exposição; este guia ensina a *remover*. HaveIBeenPwned aparece em ambos os lados, confirmando sua posição como pivô entre diagnóstico e remediação. Data brokers (Spokeo, Whitepages, BeenVerified) e SimpleLogin são primeiras ocorrências no wiki
- **Amazon FBA como único arquétipo de produto físico**: [[shimin-mohammadi]] introduz o primeiro modelo de e-commerce com produto físico no wiki — todos os arquétipos anteriores (SaaS, agência, infoproduto, GMB, leads) são digitais ou de serviço. O padrão de "5 prompts encadeados com output sequencial" se confirma (4ª iteração independente: [[jordan-lee]], [[derek-gray]], [[luna-vega]], [[shimin-mohammadi]]). Novidade estrutural: Amazon FBA elimina a barreira de logística — o operador pesquisa produto, cria marca e faz listing; a Amazon cuida do resto
- **Postiz fecha o ciclo do pipeline de conteúdo gerenciado por agentes**: com Agent CLI, Public API e integrações [[n8n]]/Make.com, o [[postiz]] é a camada de distribuição que faltava no stack de criação de conteúdo (Firecrawl para dados, Remotion para vídeo, Claude Blog para escrita — [[bestapps-ai]]). Juntos, esses repos viabilizam um pipeline onde Claude escreve e o Postiz distribui — sem intervenção humana. Padrão confirmado: terceira grande categoria de SaaS substituída por self-host open-source após [[n8n]] e [[ollama]]
- **Tier matrix de nichos como pré-filtro estratégico**: [[derek-gray]] documenta que a escolha do setor precede qualquer prospecção — Solar (God-Tier) tem CAC de $5K+, tornando $500–1K/mês trivial de justificar; Gyms (F-Tier) falham porque a decisão de compra é social, não via Google. Primeiro mapeamento explícito no wiki de setores onde Maps SEO *não funciona*
- **White-label SaaS como 4º ângulo dos repos open-source**: [[harish-bhatt]] (@codingknowledge) introduz a perspectiva de "você vira o provedor" — fork de repos com ARR bilionário de referência (Cal.com, Supabase, Ghost) e revenda do acesso como SaaS próprio. Difere estruturalmente dos três ângulos anteriores: paras-madan (operar canais com repos), bestapps-ai (substituir software caro), growai (monetizar ferramentas de IA). Aqui o repositório **é o produto** vendido ao cliente final, não o meio de construção do serviço. [[n8n]] entra no wiki como alternativa open-source ao Zapier com 400+ integrações e IA nativa
- **5º ângulo dos repos open-source — custo zero para o próprio dev/usuário (NOVO)**: segundo post de [[harish-bhatt]] enquadra os mesmos repos como eliminadores de assinaturas SaaS pessoais — [[ollama]] ($0 vs OpenAI API ~$500/mês), [[whisper]] ($0 vs Otter.ai $20/mês), Penpot ($0 vs Figma $45/editor/mês), [[n8n]] ($0 vs Zapier Pro $600/mês). Framing: "destroem $50B em receita corporativa". Introduz **[[ollama]] como primeira entrada de IA local no wiki** — modelos GPT-4 class offline, privacidade por design, sem quota de API; e **[[whisper]]** como modelo de transcrição OpenAI open-source usado diretamente, sem wrapper pago
- **Gestor autônomo com skin in the game real**: [[roman-khaneichuk]] documenta o primeiro caso no wiki onde Claude *executa trades* com capital real ($50.000, Wharton PhD, sem supervisão humana) — cruzamento entre análise financeira agêntica e execução efetiva. O padrão "30 agentes bull vs bear" é a 3ª confirmação independente do mecanismo de debate como decisão financeira (após [[tradingagents]] e [[artificial-intelligence-business]]). [[autopilot]] como camada de distribuição introduz um modelo novo: qualquer usuário delega a um agente e espelha sua execução, sem código e sem análise própria
- **SEO com IA tem duas abordagens complementares documentadas**: [[brycen-wood]] (técnica, arquivos: llms.txt + Markdown mirrors + sitemap) e [[daniel-socrates]] (dados, otimização de conteúdo existente: GSC → Claude prioriza → ajuste mínimo → solicitar indexação). A primeira prepara o site para ser lido por Google/IA; a segunda identifica e explora oportunidades de ranqueamento via dados reais. Ambas democratizam técnicas que agências cobram caro — conceito consolidado em [[seo-com-ia]]
- **Viagem como novo domínio de "substituto de serviço profissional"**: [[bestapps-ai]] documenta 7 prompts para análise de preços de voos que aplicam o padrão ROLE "analista profissional" a consumo B2C pela primeira vez. O mesmo mecanismo documentado em [[bem-estar-com-ia]] (fitness), [[finanças-com-ia]] (análise de ações) e engenharia (Harish Bhatt) funciona igualmente para viagem — o LLM internalizou know-how de revenue management de companhias aéreas. Novidade de design: Prompt 5 categoriza explicitamente 3 tiers éticos (Legitimate / Against T&Cs / Off-limits) — padrão reutilizável em qualquer domínio onde otimização pode cruzar limites legais. Primeiro conteúdo de viagem do wiki: [[viagem-com-ia]]
- **"Act like a senior engineer" como extensão do Persona Mode para engenharia de software**: [[harish-bhatt]] confirma e especializa o padrão [[Persona Mode e Output Constraints]] ([[yik-chan]]) em 11 variantes de engenharia. Cada prompt estrutura abertura + missão + constraint + entregáveis — tornando o Claude não mais um executador de comandos pontuais, mas um parceiro de nível sênior com responsabilidade de entrega. Novidade singular: Prompt 7 simula 4 papéis em cascata dentro de um único prompt (Architect → Engineer → Reviewer → Optimizer) — auto-review multi-perspectiva sem orquestração externa. 3ª contribuição de [[harish-bhatt]], completamente diferente das duas anteriores (repos open-source) — mesmo criador, segmento diferente
- **Pipeline de carreira completo — da visibilidade à performance na entrevista**: [[roshan-krishna]] fecha a lacuna final do Cluster 3. O wiki agora documenta as 3 fases da jornada de emprego com IA: **otimizar perfil** ([[bruno-souza]], [[sanskaar-singh]]) → **candidatura personalizada** ([[coding-ai-fullstack]], [[your-ai-compass]], [[career-ops]]) → **performance na entrevista** ([[roshan-krishna]]). Novidades técnicas do pipeline de 5 prompts: (1) STAR como instrução explícita ao modelo com limite temporal de 90s para resposta oral — primeira constraint de duração verbal no wiki; (2) `[INSERT YOUR STORY]` como placeholder de delegação parcial — o LLM gera tudo exceto a memória episódica pessoal; (3) "Brutal Mode" (score 0-10 + diagnóstico + versão 9+) como padrão de feedback estruturado anticomplacência
- **6ª confirmação — repos open-source como substitutos de SaaS**: [[cooper-simson]] confirma o ecossistema no "Dia 99" da sua série educacional — 7 repos que substituem $6.500/mês. Novidade: [[librechat]] como interface unificada de múltiplos LLMs (Claude + ChatGPT + Gemini sem copiar e colar). Seis fontes independentes = padrão consolidado no wiki

- **Custom Instructions como instalação permanente de ROLE — evolução do Persona Mode**: [[prakash-kumar]] documenta a primeira fonte no wiki onde a instrução de persona não é um prompt de sessão, mas instalada nas Custom Instructions — tornando-se o modo padrão de todas as conversas. O Founder Thinking Mode é o caso concreto: "seasoned operator who has built and exited companies" como contexto permanente. Distinção do Brand Voice Document em Projects ([[yik-chan]]): aquele persiste estilo de escrita para conteúdo; este persiste estilo de raciocínio para decisões. Constraint inovadora: abertura obrigatória "Here's what I'd actually do." elimina hedging estruturalmente

- **Headshot comoditizado como novo ângulo de carreira — e negative prompt como padrão de design visual**: [[artificial-intelligence-ai]] documenta a comoditização da fotografia profissional por IA e a consequente mudança do sinal de carreira: de visual ("imagem polida") para presença de nicho ("ideias vistas + audiência que confia"). 10 estilos de headshot com prompts completos (estrutura: câmera de alto nível + negative prompt + preservação de features). O negative prompt para imagem é padrão novo no wiki — complementar ao negative prompting verbal para LLMs: especificar explicitamente o que não fazer (distorção facial, artefatos, smooth excessivo) é tão importante quanto descrever o objetivo

- **Padrão repos open-source atinge CRM empresarial crítico**: [[pedro-mallet]] confirma que o ecossistema de "substitutos de SaaS via repos GitHub" (8 fontes independentes) se estende agora a sistemas como CRM (Salesforce) — categoria de ticket muito mais alto e resistência de adoção historicamente maior que ferramentas de produtividade. O padrão deixa de ser nicho (ferramentas de dev) e passa a ser tendência transversal de todo o software empresarial.

- **OpenWA: WhatsApp como novo canal de automação agêntica — 9ª confirmação do padrão open-source**: [[marc-kaz]] apresenta [[openwa]] como a primeira ferramenta de mensageria instantânea documentada no wiki. O padrão "repo GitHub substitui SaaS pago" passa a cobrir WhatsApp (antes: produtividade/dev/automação/CRM). Para o contexto brasileiro, onde WhatsApp é o canal de comunicação B2C dominante, isso habilita arquétipos de negócio inéditos no wiki: outreach de leads por WhatsApp, onboarding automatizado e AIaaS de atendimento via mensageria. REST API + Webhooks criam o ponto de integração com agentes Claude — mesma lógica da Public API do [[postiz]], mas para comunicação direta e privada em vez de broadcast

- **Segurança front-end como par complementar da segurança back-end**: [[gustavo-sextaro]] documenta 5 práticas client-side para SaaS que fecham a lacuna deixada pelos 5 fundamentos back-end de [[lucas-garcia-pit]]. O princípio é idêntico ("nunca confiar no cliente"), mas os vetores são distintos: back-end protege APIs, lógica e banco; front-end protege o bundle JS, o armazenamento local e as políticas de origem. Anti-padrão mais comum em apps vibecoded com Next.js: o prefixo `NEXT_PUBLIC_` — coloca API keys diretamente no bundle, visíveis a qualquer usuário no DevTools. A regra do LocalStorage (sem tokens, sem PII) e o cookie HTTP-only completam o modelo mental de "onde dados sensíveis podem viver no cliente": a resposta é — **em nenhum lugar acessível ao JavaScript**

- **Segunda fonte Tim Ferriss confirma DEAL como framework convergente e não-arbitrário (NOVO)**: [[think-gpt]] apresenta 4 prompts ROLE/TASK/STEPS/RULES/OUTPUT que replicam a auditoria de negócio de Ferriss (80h/semana $40K/ano → 4h/semana $40K/mês). Ângulo distinto de [[god-of-prompt]] (redesenho de carreira): aqui o foco é **auditoria de produtividade de negócio** — eliminar tarefas antes de automatizar. Meta-regra explicitada pela primeira vez: "nunca automatize algo que pode ser eliminado; nunca delegue algo que pode ser automatizado" — formaliza a sequência obrigatória dos prompts e explica por que o Prompt 3 (Autopilot) pressupõe o Prompt 2 (Elimination). [[tim-ferriss]] entra formalmente como entidade do wiki (2ª referência). Conceito atualizado: [[design-de-estilo-de-vida]] (source_count 5→6)

- **Stack de ferramentas para vibe coders iOS — vibecoding chega ao mobile nativo (NOVO)**: [[joaquin-fernandez]] documenta a primeira toolchain iOS do wiki: [[shadcn-ui]] como base de componentes (código no projeto, editável pelo LLM), [[10x-app-builder]] como gerador de app iOS nativo SwiftUI pronto para App Store por descrição em linguagem natural (sem Xcode), [[21st-dev]] como marketplace de componentes com geração generativa sob demanda. Dois padrões confirmados: (1) [[shadcn-ui]] como "base layer de todo vibe coder" — a razão técnica é que o código fica no projeto (não em node_modules), tornando-o editável pelo LLM; (2) [[21st-dev]] replica o padrão "marketplace + IA generativa" já documentado em [[smithery]] (marketplace de Skills/MCPs) — mas aplicado a componentes de UI. Novidade estrutural: [[10x-app-builder]] é o primeiro gerador de app nativo no wiki — diferente de wrappers web (React Native, Flutter), gera SwiftUI real. O equivalente web seria [[claude-code]] + [[lovable]]; para iOS, o 10X comprime tudo em um único passo. Conceito central atualizado: [[vibecoding]] (source_count 3→4)

- **Stack de ferramentas visuais para vibe coders web — animação e SVG como novas categorias (NOVO)**: [[aleeshh]] replica o gênero editorial de [[joaquin-fernandez]] ("X ferramentas que todo vibe coder deveria conhecer"), mas com foco em front-end web: [[watermelon-ui]] (componentes especializados em landing pages), [[motion-primitives]] (código de animação copy-paste), [[menace]] (app builder full-stack sem código) e [[hyke]] (gerador gratuito de backgrounds SVG). Duas lacunas do wiki preenchidas: nenhuma fonte anterior cobria animação ou geração de assets vetoriais como categorias próprias do stack de vibecoding. [[menace]] é a terceira ferramenta "descreva e apareça" full-stack documentada, após [[10x-app-builder]] (iOS) e [[lovable]] (web). Uso de "VibeCore" como variação de vocabulário para "vibe coder" confirma que o termo está se fragmentando na comunidade de criadores. Conceito central atualizado: [[vibecoding]] (source_count 4→5)

---

## Adições de 2026-12-17 (9)

- [[wiki/sources/2026-12-17_danilo-brisola-ai-real-estate-avaliador]] — AI Real Estate: 15 skills e 5 agentes para avaliar imóveis a partir de um endereço; dados são dos EUA ([[danilo-brisola]], [[ai-real-estate]], [[claude-skills]])
- Status: 149→150 fontes, 351→354 páginas

## Status do wiki

| Tipo | Quantidade |
|------|-----------|
| Fontes ingeridas | 150 |
| Páginas de fontes | 150 |
| Páginas de conceitos | 21 |
| Páginas de entidades | 180 |
| Páginas de síntese | 2 |
| **Total de páginas** | **354** |

---

## Adições de 2026-10-30

- [[wiki/sources/2026-10-30_the-fox-hd-truques-licenciamento-software]] — ⚠️ Fora do escopo IA: reel promovendo downloads não oficiais de Windows/Office; wiki não endossa, risco de malware (@The Fox HD)
- Entidade criada: [[the-fox-hd]]
- Status: 132→133 fontes, 321→323 páginas

---

## Adições de 2026-11-07

- [[wiki/sources/2026-11-05_igor-henrique-app-academia-gratuito-github]] — App de academia open source (~18 mil estrelas) com treinador de IA e hospedagem própria; amplia [[bem-estar-com-ia]] (@Igor Henrique)
- Entidade criada: [[igor-henrique]]
- Status: 135→136 fontes, 328→330 páginas

---

## Adições de 2026-11-04

- [[wiki/sources/2026-11-01_gustavo-cerqueira-skill-teach-matt-pk]] — Skill Teach ("Matt PK"): curso estruturado em arquivos + quizzes; amplia [[aprendizado-com-ia]] com skill instalável (@Gustavo Cerqueira)
- Entidade criada: [[gustavo-cerqueira]]
- Status: 134→135 fontes, 326→328 páginas

---

## Adições de 2026-11-01

- [[wiki/sources/2026-11-01_mateus-ferreira-travel-hacking-toolkit]] — Plugin gratuito de Claude Code que pesquisa 27 programas de milhas e calcula transferências de pontos; evolui [[viagem-com-ia]] de prompts para plugin agêntico (@Mateus Ferreira)
- Entidades criadas: [[mateus-ferreira]], [[travel-hacking-toolkit]]
- Status: 133→134 fontes, 323→326 páginas

---

## Adições de 2026-09-24

- [[wiki/sources/2026-09-24_ricktheengineer-principios-system-design]] — ⚠️ Fora do escopo IA: System Design 101 em 9 passos (load balancer → cache → réplicas → sharding → object storage → CDN → fila → redundância → observabilidade) e o princípio de só adicionar complexidade diante de um gargalo real (@RickTheEngineer)
- Entidade atualizada: [[ricktheengineer]] (source_count 1→2)
- Nenhum conceito de IA atualizado
- Status: 131→132 fontes, 320→321 páginas (+1 fonte)

---

## Adições de 2026-09-19

- [[wiki/sources/2026-09-19_derek-dakota-gray-google-maps-ia-tools]] — carrossel detalha, pela primeira vez de forma explícita, o stack operacional de 5 ferramentas da agência de GMB de [[derek-gray]]: [[gs-location-changer]] (prospecção remota), [[google-maps]] (lead sourcing), [[loom]] (pitch assíncrono), [[search-atlas]] (execução SEO) e [[stripe]] (cobrança recorrente) (@Derek & Dakota Gray)
- Entidades criadas: [[gs-location-changer]], [[loom]], [[search-atlas]], [[stripe]]
- Entidade atualizada: [[derek-gray]] (source_count 5→6) — 6ª fonte; confirma que as métricas de receita pararam de progredir e passaram a se repetir entre posts ($52.6K/mês, 129 clientes, 840 famílias idênticos à fonte de 09-11)
- Entidade atualizada: [[google-maps]] (source_count 5→6) — detalhamento do passo de prospecção remota via [[gs-location-changer]]
- Conceito atualizado: [[estratégia-de-negócios-com-ia]] (source_count 45→46) — nova seção com o funil de 5 ferramentas do arquétipo GMB Optimization Agency, primeira vez documentado de ponta a ponta
- Status: 130→131 fontes, 315→320 páginas (+1 fonte, +4 entidades)

---

## Adições de 2026-08-19

- [[wiki/sources/2026-08-19_vinicius-delmonego-sites-claude]] — 5 configurações (3 Claude Skills + 2 MCPs) para sites profissionais com Claude (@Vinícius Delmônego)
- Entidades criadas: [[vinicius-delmonego]], [[figma]], [[playwright]]
- Entidade atualizada: [[claude-skills]] (source_count 4→5) — nova seção "Skills de design de sites" (Milkovalski Design, Impeccable Design, Taste Skill)
- Conceito atualizado: [[vibecoding]] (source_count 5→6) — nova seção "Stack nativo do Claude para sites profissionais (Skills + MCP)"; primeira aparição de MCPs de design (Figma) e QA (Playwright) no wiki
- Status: 123→124 fontes, 293→297 páginas (+1 fonte, +3 entidades)

---

## Adições de 2026-08-21

- [[wiki/sources/2026-08-21_eduardo-cavalcanti-20-codigos-secretos]] — 20 pseudo-comandos com prefixo "/" (de uma lista de 50) para ChatGPT, Claude e Gemini, com foco em rigor analítico, decisão e anti-alucinação (@Eduardo Cavalcanti)
- Entidade criada: [[eduardo-cavalcanti]]
- Conceito atualizado: [[prompt-engineering]] (source_count 43→44) — 4ª confirmação do padrão "slash-command style activators", com duas contribuições novas: `/SOURCE`/`/RESEARCH` formalizam anti-alucinação como código; `/HANDOFF` introduz portabilidade de contexto *entre modelos* (distinto do session handoff intra-sessão de [[nate-herk]])

- [[wiki/sources/2026-08-21_ibra-ai-5-repos-github-substitutos]] — 5 repos GitHub gratuitos: All20 (Salesforce), Voicebox (ElevenLabs), Crawl4AI (Apify), NocoDB (Airtable), OpenDesign (@Ibra AI)
- Entidades criadas: [[ibra-ai]], [[all20]], [[voicebox]], [[crawl4ai]], [[nocodb]], [[opendesign]]
- Entidade atualizada: [[apify]] (source_count 2→3) — Crawl4AI documentado como primeiro concorrente open-source direto
- Conceito atualizado: [[estratégia-de-negócios-com-ia]] (source_count 41→42) — 10ª confirmação do padrão repos open-source, com duas expansões de domínio: voz/TTS (Voicebox complementa [[whisper]], fechando o pipeline bidirecional de áudio) e scraping como substituto direto do Apify (primeira comparação frontal no wiki)
- Status: 122→123 fontes, 285→293 páginas (+1 fonte, +6 entidades, +1 fonte de conceito)

---

## Adições de 2026-09-06

- [[wiki/sources/2026-09-06_ricktheengineer-escalar-banco-dados]] — ⚠️ Fora do escopo IA: progressão de arquitetura para escalar banco de dados a milhões de usuários (vertical scaling → índices → cache → réplicas de leitura → filas → particionamento → sharding), sem menção a LLMs ou ferramentas de IA (@RickTheEngineer)
- Entidade criada: [[ricktheengineer]] (fora do escopo IA)
- Nenhum conceito de IA atualizado — mesmo tratamento editorial dado a [[2026-04-24_nico_fansbuy-importacao-china]]
- Status: 124→125 fontes, 297→299 páginas (+1 fonte, +1 entidade)

---

## Adições de 2026-09-11

- [[wiki/sources/2026-09-11_derek-dakota-gray-gpt6-astra]] — carrossel usa hype de um modelo hipotético "GPT-6 Astra" (bug bounty, campanhas de UGC não verificáveis) como isca para a mesma oferta de ranqueamento no Google Maps; rebrand de @derekgray para "Derek & Dakota Gray | Digital Real Estate" (@Derek & Dakota Gray)
- Nenhuma entidade nova criada (5ª fonte de [[derek-gray]], já existente)
- Entidade atualizada: [[derek-gray]] (source_count 4→5) — rebrand para dupla documentado; nota crítica sobre progressão não auditável de receita entre as 5 fontes
- Entidade atualizada: [[google-maps]] (source_count 4→5) — confirmação do argumento de ROI com preço atualizado ($500–$800/mês)
- Conceito atualizado: [[estratégia-de-negócios-com-ia]] (source_count 42→43) — nova subseção sob GMB Optimization Agency com nota crítica sobre nome de modelo não verificável e inflação de métricas de receita entre fontes do mesmo criador
- Status: 126→127 fontes, 301→302 páginas (+1 fonte, 0 entidades novas)

---

## Adições de 2026-09-07

- [[wiki/sources/2026-09-07_skills-design-conflito-atencao]] — catálogo verificado de 10 Claude Skills de design (1 fora do ar) + primeiro relato no wiki do **conflito de atenção entre skills concorrentes**: quando múltiplas skills atacam o mesmo ponto de decisão (ex: estética visual), competem pelo mesmo espaço de atenção do contexto e o resultado deixa de ser reprodutível entre sessões (@Fabiano Carvalho)

---

## Adições de 2026-08-30

- [[wiki/sources/2026-08-30_wesley-lemes-repos-github-economia]] — 9 repositórios GitHub (1,8M+ ⭐ combinadas): [[awesome]], [[public-apis]], [[scrapling]], [[free-for-dev]], [[ollama]], [[langflow]], [[awesome-mcp-servers]], [[opendesign]], [[awesome-llm-apps]] (@Wesley Lemes / Expert em IAs)
- Entidades criadas: [[wesley-lemes]] (novo criador BR), [[awesome]], [[public-apis]], [[scrapling]], [[free-for-dev]], [[langflow]], [[awesome-mcp-servers]], [[awesome-llm-apps]] (7 novas ferramentas)
- Entidades atualizadas: [[ollama]] (source_count 2→3, 3ª confirmação independente de IA local sem custo de API), [[opendesign]] (source_count 1→2, 2ª fonte com enquadramento mais confiável que a 1ª, sem os artefatos de ASR registrados por [[ibra-ai]])
- Conceitos atualizados: [[estratégia-de-negócios-com-ia]] (source_count 44→45) — **12ª confirmação** do padrão repos open-source, com novidade estrutural: três repositórios ([[awesome]], [[public-apis]], [[free-for-dev]]) são **catálogos de descoberta** em vez de substitutos de ferramenta específica — um nível de abstração acima do padrão usual; [[ia-local]] (source_count 2→3, 3ª confirmação de Ollama); [[agentes-ia]] (source_count 30→31) — nova seção cobrindo [[langflow]] (builder visual publicável como servidor MCP, primeira ferramenta low-code de agentes no wiki) e [[awesome-mcp-servers]] (catálogo comunitário que complementa o marketplace comercial [[smithery]])
- Status: 129→130 fontes, 306→315 páginas (+1 fonte, +8 entidades)
- Entidade criada: [[fabiano-carvalho]]
- Entidade atualizada: [[claude-skills]] (source_count 5→6) — nova seção "Conflito de atenção entre skills concorrentes" + protocolo de instalação incremental (instalar uma → testar → comparar → só então a próxima)
- Conceito atualizado: [[agentes-ia]] (source_count 28→29) — nova subseção "Conflito de atenção quando micro-agentes se sobrepõem", reverso do padrão "128k+ skills disponíveis" já documentado via [[aashish-pahwa]]
- Status: 125→126 fontes, 299→301 páginas (+1 fonte, +1 entidade)

---

## Adições de 2026-08-05

- [[wiki/sources/2026-08-05_aleeshh-ferramentas-vibecore]] — Stack de 4 ferramentas visuais para vibe coders web: Watermelon UI + Motion Primitives + Menace + Hyke (@aleeshh)
- Entidades criadas: [[aleeshh]], [[watermelon-ui]], [[motion-primitives]], [[menace]], [[hyke]]
- Conceito atualizado: [[vibecoding]] (source_count 4→5)

---

## Adições de 2026-07-05

- [[wiki/sources/2026-06-28_joaquin-fernandez-ferramentas-vibecoding-ios]] — Stack de 5 ferramentas para vibe coders iOS: ShadCN + 10X + 21st Dev + Animista + Phosphor Icons (@Joaquin Fernandez)
- Entidades criadas: [[joaquin-fernandez]], [[10x-app-builder]], [[21st-dev]], [[shadcn-ui]]
- Conceito atualizado: [[vibecoding]] (source_count 3→4; nova seção "Stack de ferramentas para vibe coders iOS")

## Adições da ingestão de 2026-06-28 (1 fonte nova)

- **9ª confirmação do padrão repos open-source — WhatsApp como novo canal** — [[marc-kaz]] (@Marc Kaz) apresenta [[openwa]], API de WhatsApp 100% open-source e auto-hospedada via Docker: contas ilimitadas, zero custo por mensagem, REST API + Webhooks + painel React, licença MIT. **Distinção-chave:** esta é a primeira fonte do wiki a cobrir o canal de mensageria instantânea (WhatsApp) como surface de automação e negócio — todos os arquétipos anteriores usavam email, LinkedIn, Google Maps, redes sociais abertas ou plataformas B2B. O OpenWA viabiliza o arquétipo "agente de WhatsApp como AIaaS" de [[bruno-wambier]] a custo zero de API; e potencializa os pipelines de outreach de [[geração-de-leads-com-ia]] com um canal de conversão de altíssima taxa no mercado brasileiro. Via REST API + Webhooks, o agente Claude pode enviar e receber mensagens WhatsApp de forma bidirecional e autônoma — nova camada de comunicação para agentes documentada em [[agentes-ia]]. Criadas: [[marc-kaz]] (nova entidade-criador Internacional), [[openwa]] (nova ferramenta), [[2026-06-14_marc-kaz-openwa-api-whatsapp]] (nova fonte). Atualizadas: [[estratégia-de-negócios-com-ia]] (source_count 40→41, 9ª confirmação adicionada com nova seção sobre OpenWA e canal WhatsApp), [[agentes-ia]] (source_count 27→28, nova seção sobre WhatsApp como canal de comunicação bidirecional para agentes). [[marc-kaz]] adicionado ao mapa de Pessoas Internacional; [[openwa]] adicionado ao mapa de Ferramentas. Status: 113→114 fontes, 262→265 páginas.

## Adições da ingestão de 2026-06-25 (1 fonte nova)

- **8ª confirmação do padrão repos open-source como substitutos de SaaS — CRM empresarial** — [[pedro-mallet]] (@Pedro Mallet) apresenta CRM open source que replica as funcionalidades da Salesforce e já conta com 51.000 estrelas no GitHub. Distinção-chave: esta é a primeira confirmação do padrão em **software de gestão empresarial crítico** (CRM) — todas as anteriores eram sobre ferramentas de produtividade, automação ou infraestrutura. A Salesforce custa $25–$300/usuário/mês; a alternativa self-hosted elimina esse custo inteiramente. Novidade editorial: [[claude-code]] citado como ferramenta de customização pós-instalação — primeiro caso no wiki de LLM usado para adaptar um CRM auto-hospedado. O padrão de engajamento "comenta CRM para receber o guia" confirma que o valor está na **implementação**, não no repositório em si (convergência com [[stics-ai]] — "execução > descoberta"). Criadas: [[pedro-mallet]] (nova entidade-criador BR), [[2026-06-22_pedro-mallet-crm-open-source]] (nova fonte). Atualizada: [[estratégia-de-negócios-com-ia]] (source_count 39→40, 8ª confirmação adicionada com destaque para CRM como nova categoria). [[pedro-mallet]] adicionado ao mapa de Pessoas BR. Status: 112→113 fontes, 260→262 páginas.

## Adições da ingestão de 2026-06-20 (1 fonte nova)

- **Auto-candidatura em massa via ChatGPT agente — 500 vagas em 24h** — [[rafa-grandi]] (@Rafa Grandi) apresenta experimento de candidatura em larga escala: 4 prompts sequenciais colocam o ChatGPT em modo agente para (1) mapear os 20 cargos mais compatíveis com o currículo + keywords ATS, (2) reescrever o currículo com a **fórmula XYZ do Google** e eliminar "sinais de alerta em <10 segundos", (3) scraping autônomo de LinkedIn e Lensa com planilha de pontuação de compatibilidade, e (4) auto-candidatura personalizada por JD nas top 500 vagas. **Distinção-chave:** ChatGPT (não Claude) é o executor — o modo agente tem capacidade nativa de navegar e agir. **Contraste com [[think-entrepreneurs]] (Regra dos 75%):** ambos usam scoring, mas aqueles filtram (só aplica se ≥75%) enquanto este ranqueia e aplica em volume (top 500 com personalização automática). Criadas: [[rafa-grandi]] (nova entidade-criador BR), [[2026-06-18_rafa-grandi-candidaturas-emprego-ia]] (nova fonte). Atualizadas: [[busca-de-emprego-com-ia]] (source_count 8→9, nova seção "Auto-candidatura em massa"), [[carreira-com-ia]] (source_count 22→23, seção 15 adicionada), [[linkedin]] (source_count 7→8, Abordagem 5 adicionada). [[rafa-grandi]] adicionado ao mapa de Pessoas BR. Status: 111→112 fontes, 258→260 páginas.

## Adições da ingestão de 2026-06-18 (1 fonte nova)

- **8ª confirmação do padrão repos open-source — CRM como substituto da Salesforce** — [[pedro-mallet]] (@Pedro Mallet) apresenta CRM open source com 51.000 stars no GitHub que replica as funcionalidades da Salesforce. Primeira confirmação do padrão em software de gestão empresarial crítico (CRM). [[claude-code]] citado para customização pós-instalação. Criadas: [[pedro-mallet]], [[2026-06-22_pedro-mallet-crm-open-source]]. Atualizada: [[estratégia-de-negócios-com-ia]] (source_count 39→40). Status: 112→113 fontes, 260→262 páginas.

- **7ª confirmação independente do padrão white-label SaaS repos — ângulo execução** — [[stics-ai]] (@Stics AI) publica os mesmos 9 repos já documentados no wiki (Cal.com, Plausible, Ghost, n8n, Supabase, Medusa, AppFlowy, Coolify, Listmonk) com diferencial editorial: *"a oportunidade real não é encontrar o repositório — é saber como usá-lo, customizá-lo e transformá-lo em algo que as pessoas realmente precisam."* Este é o primeiro enquadramento focado em **execução sobre descoberta** — os seis criadores anteriores listavam os repos; @Stics AI argumenta que o repo é commodity e a vantagem competitiva está em quem customiza. Converge com o "vender outcomes, não workflows" de [[nate-herk]]. Criadas: [[2026-06-07_stics-ai-10-repos-renda-passiva]] (nova fonte), [[stics-ai]] (nova entidade-agregador). Atualizadas: [[estratégia-de-negócios-com-ia]] (source_count 38→39, 7ª confirmação adicionada), [[n8n]] (source_count 4→5). [[stics-ai]] adicionado ao mapa de Agregadores. Status: 110→111 fontes, 256→258 páginas.

## Adições da ingestão de 2026-06-16 (2 fontes novas)

- **Pipeline completo de emprego em 7 fases com Claude** — [[hollyfield-la]] (@Hollyfield lA) documenta o primeiro pipeline de busca de emprego que cobre todas as 7 fases em sequência: currículo ATS → perfil LinkedIn para 3 audiências (recrutadores, decision makers, founders) → plano de 7 dias com metas numéricas diárias → **cold outreach <75 palavras para o hiring manager** (não para o RH genérico) → cover letter com abertura ousada (sem "Estou me candidatando") → preparação completa para entrevista → **follow-up com constraint de tom emocional** ("caloroso, confiante, sem parecer desesperado"). Duas lacunas do wiki preenchidas: cold outreach direto para o hiring manager e follow-up estruturado — fases não documentadas em nenhuma das 7 fontes anteriores de [[busca-de-emprego-com-ia]]. Entidade criada: [[hollyfield-la]]. Atualizadas: [[busca-de-emprego-com-ia]] (source_count 7→8, novas seções de cold outreach, follow-up e plano de 7 dias), [[carreira-com-ia]] (source_count 21→22, nova seção 14 na tabela do Cluster 3), [[prompt-engineering]] (source_count 41→42, nova seção "Constraints de tom emocional em prompts de comunicação"), [[linkedin]] (source_count 6→7, Abordagem 4 adicionada). Status: 109→110 fontes, 254→256 páginas.

- **SEO por engenharia reversa — 4ª abordagem documentada** — [[matt-diamante]] (@Matt Diamante) apresenta pipeline de 7 passos baseado em análise do concorrente #1: Google → copiar URL do #1 → pageaudit.com para auditoria técnica → ChatGPT analisa o que o concorrente faz certo → auditar próprio site → ChatGPT identifica lacunas. Padrão central: "stop guessing — reverse engineer Google." Primeira aparição de pageaudit.com no wiki; uso de ChatGPT (não Claude) como motor de análise confirma que o padrão "LLM como analista de dados estruturados" é agnóstico de plataforma. [[seo-com-ia]] passa de 3 para 4 abordagens documentadas. [[matt-diamante]] source_count 1→2. Criada: [[2026-06-15_matt-diamante-seo-engenharia-reversa]]. Status: 108→109 fontes, 253→254 páginas.

## Adições da ingestão de 2026-06-15 (1 fonte nova)

- **Segurança front-end para SaaS: o par client-side dos 5 fundamentos back-end** — [[gustavo-sextaro]] (@Gustavo Sextaro, MVP Ao SaaS) fecha a lacuna entre segurança de servidor e segurança de cliente. Os 5 pontos documentados em [[2026-06-08_gustavo-sextaro-seguranca-saas-frontend]] formam a camada front-end que [[lucas-garcia-pit]] (5 fundamentos back-end, Dimensão 1 de [[segurança-com-ia]]) não cobria: nenhuma chave com prefixo público, source maps desativados em produção, LocalStorage sem tokens ou PII, cookies de auth com HTTP-only + Secure, Session Storage com limpeza automática e CORS/CSP configurados. Criadas: [[gustavo-sextaro]] (nova entidade-criador BR), [[2026-06-08_gustavo-sextaro-seguranca-saas-frontend]] (nova fonte). Atualizadas: [[segurança-com-ia]] (source_count 8→9, nova Dimensão 7 "Segurança do front-end", síntese expandida de 6 para 7 dimensões), [[vibecoding]] (source_count 2→3, 4ª abordagem adicionada). [[gustavo-sextaro]] adicionado ao mapa de Pessoas BR. Status: 107→108 fontes, 251→253 páginas.

## Adições da ingestão de 2026-06-02 (1 fonte nova)

- **IA democratiza fotos profissionais e comoditiza o headshot como sinal de carreira** — [[artificial-intelligence-ai]] (@Artificial Intelligence (AI)) apresenta 10 prompts de geração de headshot testados entre 10.000+ edições. O argumento central: quando qualquer pessoa pode gerar foto de nível de revista com IA, o diferencial competitivo deixa de ser a imagem polida e passa a ser a presença reconhecível num nicho. *"The headshot was the old game. The page is the new one."* Criadas: [[2026-06-02_artificial-intelligence-ai-headshots]] (nova fonte), [[artificial-intelligence-ai]] (nova entidade-agregador). Atualizadas: [[carreira-com-ia]] (source_count 20→21, nova seção 13 "Marca pessoal na era da IA"), [[prompt-engineering]] (source_count 40→41, nova seção "Prompts de geração de imagem — estrutura e negative prompts"). Status: 106→107 fontes, 249→251 páginas.

## Adições da ingestão de 2026-06-01 (1 fonte nova)

- **6ª confirmação do ecossistema de repos GitHub como substitutos de SaaS pago** — [[cooper-simson]] (@Cooper Simson | Actionable AI | Agents | AI Content) lista 7 repos gratuitos no "Dia 99" da sua série educacional sobre IA: ClaudeAds, Hyperframes, Open-Gen-AI, Agentic Inbox, CamoFox/CandleFox, Fincept Terminal/Finstep, e **LibreChat** (novidade: interface unificada para acessar Claude + ChatGPT + Gemini sem copiar e colar entre plataformas). Padrão com 6 fontes independentes = consolidado. Criadas: [[cooper-simson]] (nova entidade-criador), [[librechat]] (nova entidade-ferramenta). Atualizadas: [[estratégia-de-negócios-com-ia]] (source_count 37→38, 6ª confirmação do padrão repos), [[agentes-ia]] (source_count 26→27, CamoFox confirmado para extração de leads). Status: 105→106 fontes, 246→249 páginas.

## Adições da ingestão de 2026-05-30 (3 fontes novas)

- **Score de compatibilidade com Claude — A Regra dos 75%** — [[think-entrepreneurs]] (@thinkentrepreneurs) apresenta Claude como *scoring engine* de candidaturas: upload de currículo + Web search → Claude pontua vagas 0-100 → só aplicar onde score ≥ 75 porque ATS filtra keywords antes de qualquer humano ver. Novo ângulo no wiki: fase 0 de triagem de vagas, anterior a todos os pipelines de preparação de candidatura já documentados. Criadas: [[2026-05-29_claude-ia-busca-emprego-score]] (nova fonte), [[think-entrepreneurs]] (nova entidade). Atualizada: [[busca-de-emprego-com-ia]] (source_count 6→7, nova seção "A Regra dos 75% e Claude como Scoring Engine"). Status: 104→105 fontes, 244→246 páginas.

## Adições da ingestão de 2026-05-30 (2 fontes anteriores)

- **YC Request for Startups 2026 — Mapa de setores de alto potencial** — [[business-bulls]] sintetiza as 15 ideias do [[y-combinator]] para o verão 2026. Segundo ângulo de YC no wiki: onde construir (vs. Diana Hu: como construir). 8 setores detalhados: Agro com IA, Serviços Nativos de IA, Medicina Personalizada, Cérebro da Empresa, Defesa Antidrone, Interfaces Dinâmicas, Eletrônicos no Espaço, Supply Chain de Hardware. YC está priorizando setores "hard" além de SaaS — expansão do escopo do wiki. Criada: [[2026-05-29_business-bulls-ai-yc-setores-2026]] (nova fonte). Atualizadas: [[business-bulls]] (source_count 1→2), [[y-combinator]] (source_count 1→2, nova seção "Request for Startups 2026"), [[estratégia-de-negócios-com-ia]] (source_count 36→37, nova seção "YC Request for Startups 2026: Mapa de Setores"). Status: 103→104 fontes, 243→244 páginas.

- **Founder Thinking Mode — Claude como co-fundador permanente via Custom Instructions** — [[prakash-kumar]] (@startup.snack) documenta um modo persistente instalado uma vez nas Custom Instructions que transforma todas as conversas de negócios: o ROLE de "seasoned operator" fica ativo por padrão, sem precisar repetir o briefing a cada prompt. 5 casos de uso cobrem os pontos críticos do early-stage founder (stress test → gap competitivo → kill the spiral → receita oculta → contratação). Constraint técnica: abertura obrigatória "Here's what I'd actually do." elimina hedging. Criada: [[prakash-kumar]] (nova entidade — criador Internacional, @startup.snack). Atualizadas: [[prompt-engineering]] (source_count 39→40, nova seção "Custom Instructions como modo persistente de persona — Founder Thinking Mode"), [[estratégia-de-negócios-com-ia]] (source_count 35→36, nova seção "Claude como co-fundador operacional"). Status: 102→103 fontes, 241→243 páginas.

## Adições da ingestão de 2026-05-29 (3 fontes novas)

- **Playbook YC para Startups AI-Native (Diana Hu)** — [[founded-ceo]] documenta o playbook de [[diana-hu]] ([[y-combinator]]): 8 princípios para empresas nativas de IA, da eliminação de middleware humano à token-max como fator de produção. Arquétipo "AI founder" (per [[jack-dorsey]]) é o mais relevante para o wiki — orquestrar agentes como equipe. ⚡ Primeiro playbook greenfield no wiki (vs. [[adoção-empresarial-de-ia]] que cobre incumbentes). Criadas: [[founded-ceo]], [[y-combinator]], [[diana-hu]], [[jack-dorsey]]. Atualizado: [[estratégia-de-negócios-com-ia]] (source_count 34→35, seção YC Playbook + arquétipo na tabela), [[adoção-empresarial-de-ia]] (source_count 1→2, seção contrastiva Stanford vs. YC). Status: 101→102 fontes, 236→241 páginas.

## Adições da ingestão de 2026-05-29 (2 fontes anteriores)

- **[[postiz]]: infraestrutura open-source de gestão de mídias sociais para agentes de IA** — [[ask-gpts]] documenta a primeira ferramenta de distribuição de conteúdo cross-platform do wiki (30+ plataformas, Agent CLI, Public API, [[n8n]], Make.com, compatível com Claude). Novo padrão: **pipeline multi-agente de gestão de conteúdo** onde um agente escreve, outro agenda, outro analisa, outro otimiza. Extensão do padrão "self-host your own AI stack". Criado: [[postiz]] (nova entidade-ferramenta), [[ask-gpts]] (nova entidade-agregador). Atualizado: [[n8n]] (source_count 3→4), [[estratégia-de-negócios-com-ia]] (source_count 33→34, nova seção "Postiz: infraestrutura open-source de distribuição"), [[agentes-ia]] (source_count 25→26, nova seção "pipeline multi-agente de conteúdo"). Status: 100→101 fontes, 233→236 páginas (+1 source +2 entities).

- **5 repos GitHub de [[bestapps-ai]] para criadores de conteúdo** (3ª contribuição, ângulo distinto das anteriores): Firecrawl (scraping web), Superpowers (encadeamento de tarefas no terminal), Remotion (geração de vídeos verticais MP4), Agent Browser do Vercel Labs (automação de Chrome), Claude Blog (long-form com rubric de 100 pontos). Novo padrão documentado: **rubric de auto-avaliação antes de entregar** — Claude Blog escreve + avalia contra critério explícito antes de mostrar ao criador. Agent Browser adicionado como sub-caso do [[agentes-ia]] (ação em browser vs. extração de dados por Firecrawl). Atualizado: [[bestapps-ai]] (source_count 2→3), [[estratégia-de-negócios-com-ia]] (source_count 32→33, nova seção "Stack de Ferramentas para Criadores de Conteúdo"), [[agentes-ia]] (source_count 24→25, Agent Browser documentado). Status: 99→100 fontes, 232→233 páginas.

## Adições da ingestão de 2026-05-27 (2 fontes novas)

- **3ª confirmação do sistema Amazon KDP de [[drew-huibregtse]] — coloring books com dashboard real**: carousel de 2026-05-14 foca especificamente em livros de colorir. Novas contribuições: (1) ChatGPT entra no stack de geração de imagem ao lado de Nano Banana — primeira confirmação de ChatGPT como gerador de imagem prático no wiki; (2) prompt canônico para colorir: "Give me 40 detailed interior page descriptions for a [niche] coloring book. Each page should be unique, intricate, and optimized for print."; (3) dashboard real do KDP com datas (abr/2026): $13.392 — dado mais confiável que os números autodeclarados das fontes anteriores; (4) Tiny Gardens: $22.062/30 dias com 2.208 cópias. Atualizado: [[drew-huibregtse]] (source_count 2→3), [[amazon-kdp]] (source_count 2→3, ChatGPT adicionado ao stack), [[helium-10]] (source_count 2→3), [[estratégia-de-negócios-com-ia]] (source_count 31→32, 3ª fonte adicionada à seção Amazon KDP).
- **5 prompts de [[roshan-krishna]] para preparação de entrevistas de emprego**: cobre a fase pós-candidatura — *desempenho durante a entrevista* — que estava faltando no Cluster 3. Pipeline de 5 prompts encadeados: prever perguntas (JD → 15 Qs em 3 categorias + nota do que cada uma testa) → respostas STAR com placeholders para histórias pessoais → identificar 3 pontos fracos + follow-ups difíceis → mock interview com score 0-10 ("Brutal Mode") → cheatsheet de 60 segundos para revisar antes de entrar. Entidade criada: [[roshan-krishna]]. Atualizado: [[busca-de-emprego-com-ia]] (source_count 4→5, nova seção "Preparação para entrevistas"), [[carreira-com-ia]] (source_count 18→19, novo item 11), [[prompt-engineering]] (source_count 38→39, nova seção "STAR como instrução explícita" + "Brutal Mode" como padrão de feedback).

## Adições da ingestão de 2026-05-26 (2 fontes novas)

- **7 prompts de [[bestapps-ai]] para análise profissional de preços de voos**: abre [[viagem-com-ia]] como novo domínio do wiki (análogo a [[bem-estar-com-ia]] e [[finanças-com-ia]]). Padrão ROLE "analista profissional" aplicado a consumo B2C pela primeira vez. Destaque: Prompt 5 (fare rules) categoriza estratégias em 3 tiers éticos — primeira delimitação explícita de ética em otimização de consumo no wiki. Atualizado: [[bestapps-ai]] (source_count 1→2), [[prompt-engineering]] (source_count 37→38, extensão da seção "substitutos de serviços profissionais"). Criado: [[viagem-com-ia]] (novo conceito).
- **11 prompts de [[harish-bhatt]] para Claude como engenheiro sênior** (3ª contribuição, ângulo completamente diferente das anteriores — repos): extensão do padrão "Act like a senior X" exaustivamente aplicado a engenharia de software (audit, debug, performance, arquitetura, frontend, equipe de 4 agentes, AI Technical Lead). Atualizado: [[prompt-engineering]] (source_count 36→37, nova seção "Act like a senior engineer"), [[harish-bhatt]] (source_count 2→3, ângulo 3 documentado).

## Adições da ingestão de 2026-05-24 (1 fonte nova)

- **Segunda fonte de [[drew-huibregtse]] sobre Amazon KDP**: post de 2026-04-23 — overview do sistema de 4 passos com social proof detalhado ($21.626/30 dias, 1 livro). Complementa [[2026-05-09_drew-huibregtse-amazon-kdp]] (pipeline técnico). Retroativamente, a seção "Amazon KDP" em [[estratégia-de-negócios-com-ia]] foi adicionada com o arquétipo completo. Source_count atualizados: [[drew-huibregtse]] 1→2, [[amazon-kdp]] 1→2, [[helium-10]] 1→2, [[estratégia-de-negócios-com-ia]] 28→29.

## Adições da ingestão de 2026-05-20 (4 fontes novas — Daniel Sócrates já ingerido pelo bot)

- **Amazon KDP como arquétipo "low-content digital products"**: [[drew-huibregtse]] introduz primeiro modelo de e-commerce sem produto físico nem supply chain — livros de colorir, journals. Distingue-se de [[shimin-mohammadi]] (Amazon FBA físico) e amplia o cluster e-commerce.
- **Topical authority como 4ª abordagem em [[seo-com-ia]]**: [[matt-diamante]] (findquestions.com → uma página por pergunta) acrescenta dimensão editorial ao cluster SEO já formado por [[brycen-wood]] (técnico), [[daniel-socrates]] (GSC) e guia oficial Google ([[ai-researches-ai]]).
- **Carreira com horizonte de 5 anos**: [[prompt-prism]] é a primeira fonte que organiza carreira em horizonte de 5 anos com framework nominal (Odyssey Plan da Stanford d.school). Complementa Tim Ferriss/[[god-of-prompt]] (DEAL/10 anos) e Naval/[[simplifying-ai]]/[[ai-fied]] (Wealth Protocol).
- **Plugins como remédio de comportamento default**: [[forrest-chang]] (~42k stars no GitHub) é o primeiro autor de plugin Claude Code com tração massiva documentado — corrige 3 falhas crônicas (suposições silenciosas, sobre-engenharia, regressões) que [[boris-cherny]] / CLAUDE.md tentam mitigar via prompt. Divulgado por [[max-kelley]].
- **Padrão "dataset → Claude prioriza"** consolidado: [[google-search-console]] (SEO) + [[helium-10]] (Amazon) + [[google-maps]] ([[derek-gray]]) + balanços ([[faria-lima-elevator]]) = 4 verticais independentes onde Claude opera como **leitor de tabelas estruturadas** copiadas de ferramentas especializadas, não como gerador do zero.

---

## Adições de 2026-11-14

- [[wiki/sources/2026-11-09_harish-bhatt-7-prompts-wifi-claude]] — 7 prompts para Claude Desktop (computer use) diagnosticar Wi-Fi lento, sempre com aprovação antes de agir; reforça human-in-the-loop em [[prompt-engineering]] ([[harish-bhatt]])
- Status: 136→137 fontes, 330→331 páginas

## Adições de 2026-11-14 (2)

- [[wiki/sources/2026-11-12_ariacodez-osint-scammers-satira]] — reel de retaliação contra golpistas (rastreio de IP, dispositivos expostos); fora do escopo de IA, sem endosso; lição defensiva em [[segurança-com-ia]] ([[ariacodez]])
- Status: 137→138 fontes, 331→333 páginas

## Adições de 2026-11-14 (3)

- [[wiki/sources/2026-11-14_arshman-khalid-wifi-claude-code]] — Claude Code (no Desktop) diagnostica e corrige Wi-Fi lento com aprovação; 2ª fonte sobre Wi-Fi com Claude, ver [[wiki/sources/2026-11-09_harish-bhatt-7-prompts-wifi-claude]] ([[arshman-khalid]])
- Status: 138→139 fontes, 333→334 páginas

## Adições de 2026-11-14 (4)

- [[wiki/sources/2026-09-15_the-fox-hd-drive-cursos-gratuitos]] — ⚠️ fora do escopo IA: reel Pt 1 de "Truques Secretos" sobre repositório de cursos pagos redistribuídos; sem endosso ([[the-fox-hd]])
- Status: 139→140 fontes, 334→335 páginas
- [[wiki/sources/2026-11-14_antonio-louback-consulta-dados-pessoais]] — reel que promove serviço de consulta de dados de terceiros como "segurança pessoal"; fora do escopo de IA, sem endosso; lição defensiva em [[segurança-com-ia]] ([[antonio-louback]])
- Status: 140→141 fontes, 335→337 páginas

## Adições de 2026-12-17 (1)

- [[wiki/sources/2026-10-24_antonio-louback-fazenda-de-celulares]] — ⚠️ fora do escopo IA: reel que anuncia site de fazenda de celulares automatizada; sem demonstração nem endosso ([[antonio-louback]])
- Status: 141→142 fontes, 337→338 páginas

## Adições de 2026-12-17 (2)

- [[wiki/sources/2026-11-27_nem-blagojevic-trilha-ai-engineer-sem-mestrado]] — trilha de fundamentos em 4 etapas para AI engineer sem mestrado; o diploma só acrescenta prazos ([[nem-blagojevic]], [[andrej-karpathy]], [[aprendizado-com-ia]])
- Status: 142→143 fontes, 338→340 páginas

## Adições de 2026-12-17 (3)

- [[wiki/sources/2026-12-02_gabriel-barbosa-comandos-animacao-claude-code]] — 6 skills de animação por comando de barra no Claude Code; primeira fonte de skills para vídeo/motion ([[gabriel-barbosa]], [[claude-skills]])
- Status: 143→144 fontes, 340→342 páginas

## Adições de 2026-12-17 (4)

- [[wiki/sources/2026-12-03_well-pires-cli-anything-claude-code]] — CLI gerada pelo agente para apps sem conector; confirma CLI/API sob demanda vs MCP em [[otimização-de-tokens]] ([[well-pires]], [[cli-anything]])
- Status: 144→145 fontes, 342→345 páginas

## Adições de 2026-12-17 (5)

- [[wiki/sources/2026-12-10_livros-de-colorir-kdp-chatgpt-capafy]] — 4ª fonte de [[amazon-kdp]]: livros de colorir com ChatGPT e ferramenta dedicada; tom de expectativa rebaixada ([[estratégia-de-negócios-com-ia]])
- Status: 145→146 fontes, 345→346 páginas

## Adições de 2026-12-17 (6)

- [[wiki/sources/2026-12-10_antonio-louback-site-geradores-dados-ficticios]] — ⚠️ fora do escopo IA: site agregador de geradores de dados fictícios e consultas; sem endosso; lição defensiva em [[segurança-com-ia]] ([[antonio-louback]])
- Status: 146→147 fontes, 346→347 páginas

## Adições de 2026-12-17 (7)

- [[wiki/sources/2026-12-11_max-ai-everyday-6-claude-skills-parecem-ilegais]] — 6 skills (remoção de pegada digital, prospecção no Reddit, geolocalização de fotos, entre outras) com limites de uso ([[max-ai-everyday]], [[claude-skills]], [[segurança-com-ia]])
- Status: 147→148 fontes, 347→349 páginas

## Adições de 2026-12-17 (8)

- [[wiki/sources/2026-12-15_bruno-folle-agente-de-voz-sdr-julia]] — primeiro agente de voz do wiki: liga após o formulário, qualifica e agenda; roteiro de qualificação reaproveitável ([[bruno-folle]], [[agentes-ia]], [[geração-de-leads-com-ia]])
- Status: 148→149 fontes, 349→351 páginas

## Adições de 2026-12-19 (1)

- [[wiki/sources/2026-12-13_kelviorocha-echo-dot-assist-claude]] — Claude ou GPT num Echo Dot antigo via [[home-assistant]]; primeiro caso de LLM controlando a casa por voz ([[echo-dot-assist]], [[agentes-ia]], [[segurança-com-ia]])
- Status: 150→151 fontes, 354→358 páginas

## Adições de 2026-12-21 (1)

- [[wiki/sources/2026-12-21_bernardo-precht-evals-agentes-uber]] — evals (avaliação contínua) como diferencial de agentes; caso Uber com 5 mil+ skills, números não verificados ([[bernardo-precht]], [[uber]], [[evals-de-agentes]], [[claude-skills]])
- Status: 151→152 fontes, 358→362 páginas

## Adições de 2026-12-22 (1)

- [[wiki/sources/2026-12-13_eu-claude-codex-5-skills-gratuitas-github]] — ranking de 5 skills gratuitas em alta no GitHub; destaque para auditoria de segurança da Cloudflare ([[eu-claude-codex]], [[cloudflare-security-audit]], [[claude-skills]], [[segurança-com-ia]])
- Status: 152→153 fontes, 362→365 páginas

## Adições de 2026-12-24 (1)

- [[wiki/sources/2026-12-24_hamza-sghir-auditoria-setup-claude]] — skill gratuita que audita e limpa o setup do Claude Code; alegações de "oficial" não verificadas ([[hamza-sghir]], [[claude-skills]], [[otimização-de-tokens]])
- Status: 153→154 fontes, 365→367 páginas

## Adições de 2026-12-25 (1)

- [[wiki/sources/2026-12-08_rick-morty-tech-rederive-entender-projeto-ia]] — Rederive: skill open-source que desafia o dev a explicar as decisões do próprio projeto gerado por IA; ângulo de carreira/entrevista, nada verificado ([[rederive]], [[rick-morty-tech]], [[vibecoding]], [[aprendizado-com-ia]])
- Status: 154→155 fontes, 367→370 páginas

## Adições de 2026-12-25 (2)

- [[wiki/sources/2026-10-30_tunde-alao-handy-ditado-open-source]] — Handy: app open-source de ditado por voz instalado via Claude e comparado ao WhisperFlow; teste anedótico, nada verificado ([[handy]], [[whisperflow]], [[tunde-alao]], [[ia-local]])
- Status: 155→156 fontes, 370→374 páginas

## Adições de 2026-12-25 (3)

- [[wiki/sources/2026-10-22_tunde-alao-slash-brag-video-lancamento]] — Slash Brag: skill que gera vídeo de lançamento de 20 s; ~US$ 6 por execução, nada verificado ([[slash-brag]], [[tunde-alao]], [[claude-skills]], [[otimização-de-tokens]])
- Status: 156→157 fontes, 374→376 páginas

## Adições de 2026-12-25 (4)

- [[wiki/sources/2026-12-25_rafael-valdes-brites-claude-liga-celular-bland]] — Claude Code com número de telefone via Bland: liga ao usuário, espera em filas, reserva mesas; integração de terceiros, nada verificado ([[bland]], [[rafael-valdes-brites]], [[claude-code]], [[agentes-ia]])
- Status: 157→158 fontes, 376→379 páginas

## Adições de 2026-12-27

- [[wiki/sources/2026-12-19_matheus-hunoff-100-coisas-instalar-claude]] — Carrossel com 10 "equipes" de 6 ferramentas (skills, MCPs e subagents) para o Claude; mostra 60 das 100 prometidas.
- [[wiki/sources/2026-12-26_technology-10-prompts-financas-claude]] — Dez prompts parametrizados de finanças pessoais: renda, dívidas, gastos, negociação salarial, poupança, renda extra, painel e mentalidade.
- [[wiki/sources/2026-10-23_tunde-anthony-voice-studio-local]] — App gratuito que roda no próprio computador para clonar voz, dublar e transcrever, instalado colando um prompt no Claude Code.
- [[wiki/sources/2026-12-26_alexandre-broggio-mcp-whatsapp-meta]] — Segundo o autor, a Meta liberou um MCP oficial do WhatsApp Business que se conecta ao Claude como conector personalizado.
- [[wiki/sources/2026-12-26_louis-lee-25-plugins-claude-code]] — Cinco plugins do GitHub para o Claude Code: código mais curto, visual menos genérico, revisão de plano, leitura da web e recomendação de setup.
- [[wiki/sources/2026-12-26_lucas-valente-opengym-app-treino]] — App de treino gratuito e de código aberto, com mais de 5 mil exercícios e treinador com IA; o autor diz que a licença permite uso comercial.
- Status: 158→164 fontes, 379→396 páginas

## Adições de 2026-12-28

- [[wiki/sources/2026-12-23_nic-mauro-metodo-viral-mckeaveney-claude]] — método de vídeos curtos com o Claude como revisor (curso de 12 módulos; o autor é cofundador do [[virlo]])
- Status: 164→165 fontes, 396→400 páginas
- [[wiki/sources/2026-12-25_curso-stanford-engenharia-de-agentes-cs329z]] — curso aberto de Stanford sobre agentes, conferido na página oficial
- Status: 165→166 fontes, 400→402 páginas

## Adições de 2026-12-29

- [[wiki/sources/2026-12-29_revenda-cartao-fidelidade-digital]] — revenda de cartão de fidelidade digital a negócios locais (propaganda, sem IA)
- Status: 166→167 fontes, 402→404 páginas

## Adições de 2027-01-02

- [[wiki/sources/2027-01-01_sellbird-harvey-agente-cold-email-teste]] — teste de agente de cold email: 3 respostas em 70 envios
- Status: 167→168 fontes, 404→407 páginas
- [[wiki/sources/2026-11-24_linkedin-vagas-ultima-hora-parakeetai]] — vagas da última hora no LinkedIn e currículo por vaga (publicidade)
- Status: 168→169 fontes, 407→410 páginas
- [[wiki/sources/2026-12-21_tres-prompts-o-que-a-ia-sabe-sobre-voce]] — três prompts de autoanálise com o histórico de conversas
- Status: 169→170 fontes, 410→411 páginas
