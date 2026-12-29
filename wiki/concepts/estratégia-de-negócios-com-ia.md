---
title: "Estratégia de Negócios com IA"
type: concept
tags: [negócios, estratégia, claude, prompt-engineering, mercado, founders, distribuição, seo, reddit, google-maps, seo-local, one-person-business, dan-koe, lovable, quepo, outreach, amazon, e-commerce, amazon-kdp, topical-authority, low-content-products, open-source, custo-zero, criação-de-conteúdo, y-combinator, startups, ia-nativa, custom-instructions, founder-mode, crm, whatsapp, scraping, voz]
source_count: 50
last_updated: 2026-12-29
---

# Estratégia de Negócios com IA

> **Fontes:** 8 | **Domínio:** Aplicação de LLMs para análise estratégica e modelos de negócio nativos de IA

## Definição

Uso de Claude como parceiro de pensamento estratégico para análise de mercado, priorização de problemas, criação de ofertas e planejamento de crescimento.

## Os 7 Prompts Consolidados

Conteúdo idêntico aparece em duas fontes independentes ([[evolving-ai]] e [[business-bulls]]), confirmando que esses são os prompts de referência do nicho:

| # | Prompt | O que entrega |
|---|--------|---------------|
| 1 | Market Breakdown System | TAM/SAM/SOM + 5 tendências + 5 oportunidades + onde o capital flui |
| 2 | Problem Prioritization Engine | Top 10 problemas com score urgência × WTP × tendência |
| 3 | Offer Creation Framework | Estrutura completa de landing page por problema |
| 4 | Distribution Domination Plan | Top 5 canais + calendário de 30 dias |
| 5 | Viral Content Engine | 10 hooks + matriz de formatos + sistema semanal |
| 6 | Competitor Weakness Map | 5 concorrentes → gap analysis → posicionamento |
| 7 | Scale System | Roadmap em 4 fases: Estabilizar → Automatizar → Delegar → Escalar |

## Princípio documentado

"Input específico e estruturado gera resultados radicalmente diferentes de input genérico. A ferramenta é a mesma para todos — o diferencial é a qualidade do briefing."

## Modelos de negócio nativos de IA

[[bruno-wambier]] cataloga 5 modelos replicáveis sem escala prévia — infoprodutos (eBook, curso), mídia (YouTube narrado por IA, newsletter) e serviço (agente de WhatsApp como AIaaS a R$297/mês). Ângulo distinto dos 7 prompts: aqui a IA **constrói o produto**, não só analisa o mercado.
→ [[2026-04-07_5-negocios-automatizados-ia]]

### Mini web app focado vendido via Instagram
[[luna-vega]] apresenta arquétipo distinto: **um produto SaaS ultra-nichado** vendido exclusivamente via Instagram com pipeline integrado de 7 prompts (ideia → build → bio → carrossel → caption → reel → DM). Diferente do catálogo de [[bruno-wambier]] (5 modelos diversos) e dos 7 prompts estratégicos (análise de mercado): aqui é **vertical + hiper-focado**. Case: aluna fez $8k no 1º mês com <500 seguidores.
→ [[2026-04-17_mini-web-app-claude]]

### Arquétipo AI Agency
[[paul-hilse]] cita Dan Martell e Liam Ottley como referências de **agência de automação de IA para outras empresas** — distinto de AIaaS (agente como produto empacotado). Liam Ottley tem peça "automatizar 70% do meu negócio com Claude Code em 30 dias" como vitrine do método.
→ [[2026-04-22_7-youtubers-ia]]

### Stack de skills para fundadores (sem contratar)
[[paras-madan]] apresenta uma abordagem ortogonal: em vez de usar Claude para *planejar* o negócio, usa skills especializadas para *operar* canais de marketing sem equipe. 5 skills abertas (Meta Ads, Position Me, LinkedIn Post, Reddit ICP Monitor, Google Trends SEO) substituem media buyer, CRO consultant, copywriter, community manager e SEO analyst.
→ [[2026-04-18_paras-madan-top5-skills-founders]]

## Claude como co-fundador operacional: Founder Thinking Mode

([[prakash-kumar]], [[2026-05-29_prakash-kumar-founder-thinking-mode]])

Um único prompt instalado nas **Custom Instructions** do Claude transforma todas as conversas de negócios em aconselhamento direto de operador experiente. Distinto dos 7 prompts de estratégia de [[evolving-ai]] / [[business-bulls]] (análise de mercado, distribuição, escalonamento) e do framework de validação de [[harry]] / [[paul-graham]] (pré-produto): o Founder Thinking Mode é para *decisões operacionais do dia a dia*, não para planejamento episódico.

**Prompt de ativação:**
```
You are now in Founder Thinking Mode. Think like a first-principles operator 
who has built and exited companies. When I give you a problem — don't give 
generic advice. Give me the exact decision a seasoned founder would make. 
Include trade-offs, risks, and what most people miss. Start every response 
with: 'Here's what I'd actually do.'
```

**5 casos de uso para founder (cobrem os principais pontos de decisão):**

| Situação | O que o Claude entrega |
|----------|----------------------|
| **Stress test** | Series A investor perspective: o que quebra primeiro, ponto cego, o que o top 3% faz diferente |
| **Gap competitivo** | 3 movimentos para tornar o concorrente irrelevante em 12 meses, ranqueados por velocidade de execução |
| **Decisão paralisada** | Análise em 10 min: o que quebra se errar, o que você otimiza vs. deveria, conselho de quem já cometeu o erro |
| **Receita oculta** | 3 ângulos de monetização ranqueados por effort-to-return, com plano de teste em 2 semanas sem reconstruir nada |
| **Contratação** | 5 perguntas que separam A-players + 1 red flag do mês 3 detectável em 30 minutos |

**Diferencial estrutural**: a instrução é instalada uma vez nas Custom Instructions — o usuário simplesmente descreve o problema, sem repetir o ROLE a cada conversa. Complementa a lógica dos 7 prompts de [[evolving-ai]] para análise de mercado; onde aqueles usam estrutura ROLE/TASK/STEPS, aqui o modo é o contexto permanente de todas as trocas.

→ [[2026-05-29_prakash-kumar-founder-thinking-mode]]

## Validação de ideias antes de construir (pré-estratégia)

[[harry]] documenta 5 prompts sequenciais com framework [[paul-graham]] que **antecedem** toda estratégia — usados antes de qualquer código ou planejamento de mercado:

| # | Prompt | O que responde |
|---|--------|----------------|
| 1 | Pressure Test | A suposição central é verdadeira? Quais as falhas fatais? |
| 2 | Validate Problem | É uma dor real (painkiller) ou inventada (vitamina)? |
| 3 | Map Competitors | Quem são os concorrentes — incluindo o comportamento atual? |
| 4 | First 10 Customers | Como encontrá-los manualmente, sem automação? |
| 5 | MVP in 2 Weeks | Qual a menor versão que testa a suposição mais arriscada? |

Diferencial em relação aos 7 prompts de estratégia ([[evolving-ai]] / [[business-bulls]]): aqueles pressupõem um produto existente — este framework é a etapa anterior, para decidir se vale construir.
→ [[2026-04-23_harry-validacao-startup-paul-graham]]

## Distribuição como vantagem: Reddit + Programmatic SEO

[[starter-story]] documenta o case de Joseph: dois produtos escalados para $3M+ ARR (150K+ usuários, #5 G2 fastest growing, $250K/mês) usando um playbook de distribuição em duas etapas sequenciais:

1. **Reddit "hand-to-hand combat"** — primeiros 100 clientes obtidos via participação ativa em comunidades, sem automação ("do things that don't scale")
2. **Programmatic SEO** — motor de distribuição escalável acionado após validação inicial

Padrão convergente com outros dados do wiki: [[brycen-wood]] (SEO 1ª página com 3 arquivos) + [[paras-madan]] (Reddit ICP Monitor Skill + Google Trends SEO Skill para founder solo). IA acelera ambas as etapas: geração de conteúdo programático em escala e monitoramento automatizado de comunidades.
→ [[2026-04-22_starter-story-joseph-3m-arr]]

### GMB Optimization Agency (SEO local como serviço recorrente)

[[derek-gray]] apresenta um arquétipo de negócio operacionalmente detalhado: **agência de otimização de Google Business Profile**, executada com stack de IA e modelo de receita recorrente. Documentado em duas fontes com crescente nível de detalhe.

**Fonte 1** ([[2026-04-05_derek-gray-renda-recorrente-google-maps]]):
- **Mercado-alvo**: negócios locais rankeados #6–20 no Google Maps — visíveis, mas "invisíveis" para a maioria dos clientes
- **Precificação**: retainers de $500–$1K/mês por cliente (Derek reporta $10K/mês)
- **Entrega completa por IA**: 8 prompts cobrem todo o ciclo — análise de mercado → prospecção → conteúdo GBP → respostas de reviews → auditoria SEO → keywords → lead magnets → aquisição
- **Barreira de entrada baixa**: não exige código, não exige plataforma própria

**Fonte 2** ([[2026-05-09_derek-gray-google-maps-claude-monetizacao]]) — stack completo com ferramentas específicas:

```
Google Maps (sweet spot) → Claude (briefs + outreach) → Lovable (landing page) 
→ Outreach (<70 palavras, nunca mencionar IA) → Quepo (95% automatizado)
```

| Ferramenta | Papel no pipeline |
|-----------|------------------|
| [[google-maps]] | Identificar negócios (5+ anos, <80 reviews, sem site, 3.9+ ⭐) |
| Claude | Gerar diagnóstico (50 palavras) + brief do site (100 palavras) + mensagem fria (<70 palavras) em tabela CRM |
| [[lovable]] | Construir landing page mockup em 5 minutos → URL ao vivo para enviar no outreach |
| [[quepo]] | Agente de IA: auditorias, otimização orgânica, gestão de conteúdo e reviews — 95% automatizado |

**Argumento de ROI para o cliente**: top 5 da Map Pack captura 60% dos cliques. Custo equivalente em PPC = $4.000–$6.000/mês para 100 cliques. Proposta: $500/mês.

**Escalonamento**: 10 clientes → $5K/mês; 20 clientes → $10–20K/mês.

**Resultado documentado**: $12K/mês em 6 meses sem cold-calling ou habilidades técnicas.

Diferença dos modelos anteriores: aqui a IA **opera e entrega o serviço** (não só analisa ou distribui), e o canal de entrega (Google Maps) é o mesmo canal de prospecção.

### Tier matrix de nichos: quais setores priorizar para AI agents

([[derek-gray]], [[2026-05-11_derek-gray-setores-tier-agentes-ia]]) — 4ª fonte de Derek Gray no wiki

Antes de prospectar, a escolha do setor determina o potencial de ROI. Derek classifica 6 nichos de serviços locais com base em ticket médio, recorrência e comportamento de compra do consumidor:

| Setor | Tier | Recorrência | Por que funciona |
|-------|------|-------------|-----------------|
| Window Replacement | **S-Tier** | $500–1K/mês | $5K–40K/projeto; pesquisa extensa antes de comprar; 1 cliente paga o ano |
| Solar Installation | **God-Tier** | $500–1K/mês | CAC já é $5K+; invoice paga em 5 min — o cliente está treinado a pagar |
| Epoxy Flooring | **A-Tier** | $800/mês vitalício | $8K–20K/projeto; prospera com fotos e reviews no Google |
| Pest Control | **B-Tier** | $400–600/mês (verão) | Modelo recorrente essencial; proprietários não são tech-savvy |
| Plumbers | **D-Tier** | $300–600/mês | Boa retenção; já sobrecarregados; pagam para rankar "plumber near me" |
| Gyms | **F-Tier** | $300/mês máx | Escolha por amigos, não por Google — Maps optimization não funciona aqui |

**Insight crítico sobre Gyms (F-Tier)**: é o primeiro exemplo explícito no wiki de uma categoria que *parece* óbvia para SEO local mas onde o canal (Google Search) não é o vetor de decisão — consumidores escolhem academia por indicação social.

**Setup mínimo documentado**: LegalZoom $249 (uma vez) + Claude Pro $20/mês + Loom Premium $15/mês + Google Professional Email $20/mês = $55/mês em software. Menor barreira de entrada de qualquer arquétipo de negócio do wiki.

**Critério de lead**: Google Maps ranking #7–25, 4–5 estrelas → lista de 15–20 potenciais clientes.

**Progressão de renda pessoal documentada**: após 36 meses com agentes de IA (GBP + websites + produtos digitais) → $50K/mês passivos.

### 5ª fonte — rebrand para dupla e hype de "GPT-6 Astra" como isca

([[derek-gray]], [[2026-09-11_derek-dakota-gray-gpt6-astra]])

A conta rebranda para "Derek & Dakota Gray | Digital Real Estate". A oferta central não muda (GMB ranking, agora $500–$800/mês, 95% automatizado por agentes), mas o post usa como gancho dois exemplos não verificáveis atribuídos a um modelo hipotético chamado "GPT-6 Astra" — bug bounty hunting ($200 em 16h) e campanhas de UGC (62 campanhas, 2,6B views orgânicas, $0 em ads) — antes de fazer o pivot para a oferta real.

> ⚠️ **Nota crítica**: "GPT-6 Astra" não corresponde a nenhum modelo publicamente documentado até o momento. Tratar os exemplos associados a ele como anedota de marketing, não como caso verificado. Padrão relevante para o wiki: **anedotas não auditáveis de "agente ganhou dinheiro sozinho" usadas como isca retórica, desconectadas do produto realmente vendido** (aqui, a agência de GMB).

> ⚠️ **Progressão não auditável de receita**: $10K/mês (04-05) → $12K/mês em 6 meses (05-09) → $50K/mês pessoal em 36 meses (05-11) → $52.670/mês em 7 meses, 129 clientes (09-11). Consistente com padrão de prova social inflacionada em lead-gen no Instagram, não com série temporal confiável de um mesmo negócio.

→ [[2026-09-11_derek-dakota-gray-gpt6-astra]]

## Repositórios open-source como modelo de monetização

[[paras-madan]] apresenta 6 repositórios open-source voltados explicitamente para **gerar renda via IA** — distinto dos arquétipos anteriores, que usam IA como ferramenta; aqui o repositório open-source **é o produto de negócio**:

| Repositório | Função | Modelo de valor |
|-------------|--------|----------------|
| `claude-ads` | Auditoria de anúncios em 7 plataformas, saúde 0-100 | Cortar desperdício de budget em ads |
| `toprank` | Plugin SEO no Claude Code, análise de Search Console | Identificar receita vs despesa |
| `context-mode` | Reduz 98% do contexto em 14 plataformas | Tokens como commodity — zero para o usuário |
| Navegador Stealth | Firefox + C++, bypassa Cloudflare sem config | Extração de dados de sites protegidos |
| [[tradingagents]] | Multi-agent LLM: debate entre analistas especializados | Decisões de trading autônomas |
| HKUDS/AI-Trader | Agente entra lendo `SKILL.md`, FastAPI + dashboard ao vivo | Plataforma de trading plug-and-play para agentes |

**Padrão distinto**: os arquétipos anteriores usam IA para *operar* um negócio (agência, SaaS, infoproduto); estes repositórios usam IA como *motor interno* de produtos financeiros e de marketing — o retorno é direto (economia de budget, ganhos de trading, dados extraídos).
→ [[2026-04-30_paras-madan-repos-monetizacao]]

### Repos como substituição direta de softwares de alto custo (segundo ângulo)

[[bestapps-ai]] apresenta um enquadramento complementar: os repos não são apenas ferramentas — eles são **substitutos diretos de produtos B2B de cinco dígitos**:

| Repositório | Substitui | Custo evitado |
|-------------|-----------|---------------|
| `Fincept-Corporation/FinceptTerminal` (17.4k⭐) | Bloomberg Terminal | $24.000/ano |
| `AgriciDaniel/claude-ads` (3.7k⭐) | Agência de auditoria de anúncios | $2.000/cliente |
| `anil-matcha/open-gen-ai` (10k⭐) | HeyGen + Midjourney + Runway | $100+/mês |
| `cloudflare/agentic-inbox` (1.8k⭐) | Ferramentas de AI email management | — |
| `heygen-com/hyperframes` (12.6k⭐) | Timeline editors de vídeo | — |

**Distinção do ângulo paras-madan**: aqueles repos usam IA para *operar* canais (SEO, ads, tokens); estes substituem *produtos proprietários* inteiros — o usuário deixa de pagar a assinatura, e quem entrega o setup cobra uma fração do valor. Ex.: Claude Ads → vender auditoria por $1.500/cliente em vez de a agência cobrar $2.000.

**Convergência**: `claude-ads`, `context-mode`, `fincept-terminal`, `open-gen-ai`, `agentic-inbox`, `hyperframes` e `vibe-trading` aparecem em pelo menos duas das três fontes independentes (paras-madan, bestapps-ai, growai), confirmando esses repositórios como referência consolidada do ecossistema.
→ [[2026-05-01_bestapps-ferramentas-open-source]]

**Quarto ângulo — white-label SaaS: tornar-se o provedor** ([[harish-bhatt]], [[2026-05-16_harish-bhatt-repos-renda-passiva]]):

@codingknowledge apresenta 9 repos com enquadramento radicalmente diferente dos anteriores: não "corte de custo" (bestapps), não "operação de canais" (paras-madan), não "$10K/mês" (growai), mas **"você vira o provedor de SaaS"** — fork → self-host → white-label → vender acesso como serviço recorrente. A prova social vem das métricas das empresas originais:

| Repo | Substitui | Modelo de monetização | Referência |
|------|-----------|----------------------|------------|
| Cal.com | Calendly | $200/mês por cliente profissional (dentistas, advogados) | $5M ARR em 3 anos |
| Plausible Analytics | Google Analytics | $50/mês por cliente para agências | 2 fundadores → 7 dígitos |
| Ghost | Substack | 1.000 leitores × $5/mês = $60K/ano, 100% margem | CMS mais popular |
| [[n8n]] | Zapier | $500–$2.000 por configuração de automação | $14M captados |
| Supabase | Firebase | SaaS a $29–$99/mês, fim de semana para construir | $116M captados |
| Medusa | Shopify | 5% por venda, sem rev share ao Shopify | — |
| AppFlowy | Notion | Self-hosted para empresas com privacidade de dados | $30M captados |
| Coolify | Vercel / Heroku | $20/mês por gerenciamento de deploys | — |
| Listmonk | Mailchimp | Emails ilimitados (custo AWS) → revenda a 10x | — |

**Diferença estrutural**: enquanto os ângulos anteriores usam repos como *ferramentas* (para operar a própria agência ou cortar custos), aqui o operador se torna um *SaaS provider* — o produto entregue ao cliente final **é** o repo white-labeled. É o modelo de negócio das próprias empresas (Cal.com, Ghost, Supabase) replicado em menor escala.

**n8n como ponto de convergência**: já documentado como "Zapier open-source" para montar automação agency, é o repo que mais se alinha com os arquétipos de AI Agency ([[jordan-lee]], [[paul-hilse]]) — a diferença é que aqui o stack de automação é propriedade do operador, não plataforma terceirizada.
→ [[2026-05-16_harish-bhatt-repos-renda-passiva]]

**Confirmação independente do 4º ângulo** ([[today-in-ai]], [[2026-05-18_today-in-ai-repos-renda-passiva]]): aitickerdaily/curatedai.net publica os mesmos 10 repos com enquadramento idêntico — nichos verticais mais específicos (Cal.com para dentistas/advogados a $200/mês; Plausible para agências a $50/mês por cliente; Penpot para agências com restrições de cloud; Listmonk: custo AWS → revenda com markup). Fonte totalmente independente de [[harish-bhatt]]: confirma que o ângulo "white-label SaaS via fork" é padrão circulante na comunidade, não produção de um criador isolado. Padrão de 3 fontes sobre repos = consolidado no wiki.

**Quinto ângulo — custo zero pessoal e de desenvolvedor** ([[harish-bhatt]], [[2026-05-21_harish-bhatt-repos-ilegais]]):

Segundo post de @codingknowledge no wiki, com enquadramento voltado ao usuário final e ao desenvolvedor indie: **"pare de pagar o SaaS, use o equivalente gratuito"**. O framing de "repos que parecem ilegais de usar" destaca a desproporcionalidade entre custo zero e valor entregue:

| Repo | Substitui | Custo evitado |
|------|-----------|--------------|
| [[ollama]] | OpenAI API | ~$500/mês (devs) |
| Whisper | Otter.ai | $20/mês |
| Foooocus | Midjourney | $30/mês |
| Plausible Analytics | Google Analytics 360 | $150K/ano (enterprise) |
| AppFlowy | Notion | $20/usuário/mês |
| Penpot | Figma | $45/editor/mês |
| [[n8n]] | Zapier Pro | $600/mês |
| Cal.com | Calendly Teams | $16/usuário/mês |

**Distinção estrutural**: os ângulos anteriores enquadram repos como veículos de receita para o operador (cortar custo alheio, operar canal, white-label SaaS). Este ângulo enquadra repos como veículos de economia para o **próprio usuário** — o retorno é direto via eliminação de assinatura.

**Ollama como novidade no wiki**: primeira documentação de execução de LLMs offline — custo zero de API, privacidade por design, sem dependência de rede. Introduz o tema de "IA local" ainda ausente no wiki.

→ [[2026-05-21_harish-bhatt-repos-ilegais]]

**Terceiro ângulo — monetização direta** ([[growai]], [[2026-05-08_growai-10-ferramentas-gratuitas]]):

@GROWAI apresenta os mesmos repositórios com enquadramento editorial distinto: não "corte de custo" (bestapps) nem "operação de canais" (paras-madan), mas **"ferramentas para faturar $10K/mês"**. Detalhe novo: Claude Ads documentado com modelo de negócio específico — *"sell this as a custom ad audit service for $1,500 a pop"* — mais granular do que qualquer fonte anterior. Fincept Terminal ganha novo detalhe: 37 agentes IA embutidos baseados nas metodologias de Buffett, Munger e Lynch.
→ [[2026-05-08_growai-10-ferramentas-gratuitas]]

**6ª confirmação independente do ecossistema** ([[cooper-simson]], [[2026-06-01_cooper-simson-7-repos-substituem-saas]]):

Reel do "Dia 99 da série actual AI" — 7 repos que substituem $6.500/mês em SaaS. Ferramentas mencionadas coincidem com as já documentadas (ClaudeAds, Hyperframes, Open-Gen-AI, Agentic Inbox, CamoFox/CandleFox) + novidade: **[[librechat]]** como interface unificada de múltiplos LLMs (Claude + ChatGPT + Gemini em um só lugar), primeira menção no wiki. Six fontes independentes confirmam o mesmo padrão: repositórios GitHub gratuitos como substitutos diretos de SaaS pago — padrão consolidado.

→ [[2026-06-01_cooper-simson-7-repos-substituem-saas]]

**7ª confirmação independente — ângulo execução > descoberta** ([[stics-ai]], [[2026-06-07_stics-ai-10-repos-renda-passiva]]):

@Stics AI confirma os mesmos 9 repos (Cal.com, Plausible, Ghost, n8n, Supabase, Medusa, AppFlowy, Coolify, Listmonk) com diferencial editorial: **"a oportunidade real não é encontrar o repositório — é saber como usá-lo, customizá-lo e transformá-lo em algo que as pessoas realmente precisam."** Converge com o "vender outcomes, não workflows" de [[nate-herk]]: o repo é commodity, a vantagem está em quem executa. Enquadramento: "GitHub repos that quietly print money while you sleep."

→ [[2026-06-07_stics-ai-10-repos-renda-passiva]]

**8ª confirmação independente — CRM como substituto da Salesforce** ([[pedro-mallet]], [[2026-06-22_pedro-mallet-crm-open-source]]):

@Pedro Mallet apresenta um CRM open source que replica as funcionalidades da Salesforce e atingiu **51.000 estrelas no GitHub**. Distinto de todas as confirmações anteriores: desta vez o padrão se aplica a **software empresarial crítico de gestão de clientes** (não ferramentas de produtividade ou infraestrutura). Salesforce custa $25–$300/usuário/mês — a alternativa self-hosted elimina esse custo inteiramente. Novidade: [[claude-code]] mencionado como camada de personalização do CRM após instalação — primeiro caso no wiki de LLM usado para customizar um sistema CRM auto-hospedado. O padrão "comenta X para receber o guia" confirma que o valor percebido está na **implementação**, não no repo em si (convergência com [[stics-ai]] — "execução > descoberta").

→ [[2026-06-22_pedro-mallet-crm-open-source]]

## One-Person Business: o modelo de Dan Koe reverse-engineered com Claude

[[ai-fied]] apresenta o arquétipo mais restritivo do wiki: **zero funcionários, 4 horas/dia, $6M de receita**. O modelo de [[dan-koe]] é "reverse-engineered" em 5 prompts sequenciais que cobrem o ciclo completo:

| Prompt | Objetivo | Princípio central |
|--------|----------|------------------|
| **Find Your $1M Idea** | Interseção skills × interesses → posicionamento | Clareza de monetização em 90 dias |
| **Turn Your Skill Into an Offer** | Oferta que vende *transformação*, não tempo | Preço ancorado no resultado, nunca nas horas |
| **Build a Content System** | Um tópico × N plataformas → autoridade | Sustentável > impressionante no papel |
| **Build a Sales System** | Funil que qualifica + nutre + converte | Zero chamadas de vendas; valor antes de pedido |
| **Scale Without Hiring** | Conhecimento → produto digital → renda passiva | Nunca recomendar contratação |

**Diferencial dos arquétipos anteriores**: enquanto a AI Sales Agency ([[jordan-lee]]) usa agentes para operar o funil e o GMB Agency ([[derek-gray]]) usa IA para entregar o serviço, o modelo Koe usa IA para *construir o sistema inteiro* — o objetivo final é que o negócio rode sem o criador presente ("runs without you"). A restrição de "uma pessoa" não é limitação temporária, mas princípio de design.

**Convergência com outros frameworks**: o Prompt 5 (escalonamento via produto digital) é operacionalmente idêntico ao "Productize Yourself" de [[naval-ravikant]] — mas com roteiro de 12 meses e marcos mensais de receita.
→ [[2026-04-30_ai-fied-dan-koe-negocio-solo]]

## AI Sales Agency: pipeline completo de vendas com agentes especializados

[[jordan-lee]] apresenta o arquétipo mais operacional do wiki: uma **agência de vendas de IA** onde três agentes cobrem todo o funil — do outreach ao contrato assinado — sem que o operador precise de código ou background técnico.

| Componente | Função | O que elimina |
|-----------|---------|--------------|
| **AI SDR** | Agenda chamadas automaticamente | Cold outreach manual e insegurança no contato inicial |
| **Sales Call Analyzer** | Analisa gravação → doras, objeções, follow-up | Intuição: vendedor entra com "cheat sheet" em vez de suposições |
| **AI Consultant** | Transcript → proposta personalizada | Pesquisa manual de qual solução serve ao prospect |

**Modelo de valor**: cobrar $3K por cliente que economiza $30–50K/ano em pessoal. O argumento é "você entrega dinheiro grátis e fica com uma pequena parte".

Diferencial dos modelos anteriores: aqui a IA **vende o serviço e entrega o serviço** — o pipeline de aquisição de clientes é inteiramente agêntico, não só a entrega.
→ [[2026-04-15_jordan-lee-vendas-sistema-ia]]

### Playbook operacional completo da AI Agency: 7 prompts de Jordan Lee

Segunda fonte de [[jordan-lee]], publicada via [[your-ai-compass]], documenta o **ciclo operacional completo** da AI Agency em 7 prompts sequenciais — produto concreto: AI receptionist vendido a negócios por $2K–$5K (ou $10K/mês em retainer).

| # | Prompt | Objetivo |
|---|--------|---------|
| 1 | **Niche Domination** | Colar 10 setores + perguntar qual tem maior potencial de automação por IA sub-$100/mês |
| 2 | **Offer Builder** | Gerar oferta em 3 níveis: $2K (Quick Install), $5K (Full Setup), $10K/mês (Retainer) |
| 3 | **Cold Email Machine** | 5 variações de email frio por nicho, <90 palavras, liderando com custo do processo manual |
| 4 | **Objection Destroyer** | 5 objeções → reframe em 2 frases ancorado em número ou case study |
| 5 | **Onboarding Playbook** | Checklist do cliente: o que trazer, o que configurar no Dia 1, o que mostrar no Dia 7 |
| 6 | **Upsell Identifier** | Ferramentas de IA que economizam ou aumentam receita do cliente (ex: Qualified $500-700/mês, Taplio $99-150/mês) |
| 7 | **CEO Weekly Report** | Análise do próprio pipeline da agência: leads → calls → deals → receita → onde está perdendo |

**Modelo projetado**: 7 prompts + acquisity.ai (scraping + email + agendamento automático) → $2K/mês por cliente → $10K/mês em 12 meses.

Complemento da fonte anterior: enquanto [[2026-04-15_jordan-lee-vendas-sistema-ia]] descreve os 3 agentes de vendas, esta fonte documenta **o que os agentes entregam ao cliente final** (AI receptionist) e **como o operador gerencia o negócio** (CEO Weekly Report).
→ [[2026-04-30_your-ai-compass-7-prompts-agencia-ia]]

## Amazon KDP: low-content digital products com IA e renda passiva

[[drew-huibregtse]] documenta o arquétipo **zero supply chain** do wiki: livros de colorir, journals e planners gerados majoritariamente por IA e distribuídos pela Amazon via KDP — sem produto físico, fabricante, frete ou funcionários.

| Etapa | Ferramenta | Critério de sucesso |
|-------|------------|-------------------|
| **1. Pesquisa de nicho** | [[helium-10]] | Alto volume de buscas + baixo review count nos top resultados + títulos fracos |
| **2. Geração de conteúdo** | Claude ou ChatGPT (prompts) → Gemini / Leonardo / Freepik (imagens) | Cada página em minutos, sem design ou terceirização |
| **3. Design de capa** | Canva (template KDP) | Capa profissional em 10 minutos |
| **4. Publicação** | kdp.amazon.com | Ao vivo em 24–72h; 300M compradores ativos; royalties automáticos |

**Métricas documentadas**: $21.626 em 30 dias com 3.025 cópias de um único livro de colorir ("Cozy Cuties"). Alunos: $100K em vendas totais, 20K+ produtos vendidos — sem background prévio em publicação, design ou audiência.

**Princípio editorial**: "o produto digital não tira férias, não pede aumento e fica na Amazon para sempre" — a "vantagem desleal" é que o ativo trabalha 24/7 após o esforço inicial de criação.

**Diferença estrutural em relação ao Amazon FBA** ([[shimin-mohammadi]]): KDP elimina qualquer supply chain (o produto é um arquivo PDF); FBA ainda requer fabricante, estoque e logística — apenas o canal de distribuição é o mesmo.

→ [[2026-04-23_drew-huibregtse-sistema-amazon-kdp]] (visão geral do sistema e social proof)
→ [[2026-05-09_drew-huibregtse-amazon-kdp]] (pipeline técnico de 5 prompts Claude)
→ [[2026-05-14_drew-huibregtse-livros-colorir-ia]] (3ª confirmação: foco em coloring books; ChatGPT como gerador de imagem; dashboard real $13.392/mês; Tiny Gardens $22.062/30 dias)

## Amazon FBA com Claude: e-commerce físico lançado com 5 prompts

[[shimin-mohammadi]] documenta o único arquétipo de **produto físico** do wiki — enquanto todos os demais modelos são digitais (SaaS, agência, infoproduto, leads), aqui o Claude orienta o lançamento de um produto na Amazon FBA do zero:

| # | Prompt | Entrega |
|---|--------|---------|
| 1 | **Find a winning product** | 10 itens domésticos de baixa concorrência com >$60K/mês em vendas |
| 2 | **Find a manufacturer** | Fabricantes com baixo MOQ, OEM/ODM, amostras grátis |
| 3 | **Create a brand** | Nome + slogan + conceito de logo sem trademark |
| 4 | **Create Product Description** | Listing Amazon SEO-otimizado com bullet points ricos em keywords |
| 5 | **Create profitable launch plan** | Roteiro de 6 fases até $10K/mês, com estimativas de custo |

**Métricas do exemplo documentado** (Cleaning Gel Tablets → marca Dissolv): preço $18,99, margem líquida 28%, ~870 unidades/mês, timeline 7–9 meses para $10K de lucro líquido.

**Diferencial dos arquétipos anteriores**: a Amazon é o canal de distribuição *e* de fulfillment — o FBA cuida do envio em cada venda. Quem opera não precisa lidar com logística. A IA faz pesquisa de produto, fabricante, marca, SEO e plano; a Amazon faz o resto.

**Convergência com outros arquétipos**: o pipeline sequencial de 5 prompts com output encadeado é o mesmo padrão de [[jordan-lee]] (AI Sales Agency), [[derek-gray]] (GMB Agency) e [[luna-vega]] (Mini web app) — o que muda é o canal de distribuição e a natureza do produto (físico vs. digital).

→ [[2026-05-09_shimin-mohammadi-amazon-claude]]

## Vender outcomes, não workflows

([[nate-herk]], [[2026-05-03_nate-herk-6-habilidades-claude-code]])

Framework de posicionamento para quem vende automações com IA, extraído de 400h de experiência com clientes reais:

- **Erro comum**: tentar vender o workflow (as seis skills, as ferramentas, o processo técnico)
- **Correto**: vender o **resultado de negócio** — "10 horas economizadas por semana", "erros humanos eliminados", "mais leads em menos tempo"
- O cliente não se importa com quantas linhas de código foram escritas ou quais ferramentas foram usadas — importa que o sistema funcione quando o negócio depende dele
- **Ponto de entrada para iniciantes**: escolher uma skill, aprender, construir 2–3 workflows com ela e mostrar um demo — o cliente compra o que vê funcionar

**Convergência com outros frameworks**:
- [[jordan-lee]] (AI Sales Agency): "você entrega dinheiro grátis e fica com uma pequena parte" — o argumento de venda é o ROI financeiro mensurável
- [[paras-madan]] (Stack de skills): as 5 skills não são vendidas como features, mas como substitutos de profissionais ($2.000/cliente vs. contratar equipe)
- Princípio unificador: a venda de IA é sempre a venda do *delta* que ela entrega ao cliente

→ [[2026-05-03_nate-herk-6-habilidades-claude-code]]

## IA local como infraestrutura de custo zero

([[hasan-toor]], [[2026-05-24_hasan-toor-modelos-ia-offline]])

Todo arquétipo de negócio documentado acima incorre em custo de API de LLM. [[hasan-toor]] documenta como eliminar esse custo completamente com IA local — o que muda o cálculo de viabilidade de todos os arquétipos:

| Solução paga | Alternativa local | Custo evitado |
|-------------|------------------|---------------|
| Claude Pro $20/mês | Qwen3:8B via [[ollama]] (geral) | $20/mês |
| OpenAI API ~$500/mês | Qwen3.6:27B local (código) | ~$500/mês |
| Qualquer API LLM | DeepSeek-R1:8B local (raciocínio) | — |

**Requisito técnico mínimo**: laptop com 16GB RAM roda modelos 7B–8B ("ponto ideal") em qualidade comparável ao Claude; a API local é OpenAI-compatível, portanto qualquer pipeline existente aponta para `http://localhost:11434` sem mudança de código.

**Habilitador**: quantização **Q4_K_M** — permite rodar Llama 4 70B em ~40GB em vez de ~140GB; Ollama aplica por padrão.

**Distinção dos arquétipos de repos anteriores**: os ângulos de [[harish-bhatt]], [[bestapps-ai]] e [[growai]] documentam repos que *operam* o negócio ou *substituem* SaaS de terceiros; este framework elimina o custo do motor cognitivo em si — a fundação de todos os outros arquétipos.

Conceito central: [[ia-local]]

→ [[2026-05-24_hasan-toor-modelos-ia-offline]]

## SEO com IA como tática de otimização de conteúdo existente

([[daniel-socrates]], [[2026-04-08_daniel-socrates-seo-ia]])

Workflow de baixo custo para subir posições no Google sem criar nova página — complemento ao SEO técnico de [[brycen-wood]]:

1. Google Search Console → Desempenho → ativar Posição Média
2. Filtrar consultas por posição (palavras "quase ranqueando", tipicamente posições 6–20)
3. Copiar dados → Claude: pedir lista priorizada de "ganhos rápidos"
4. Escolher palavra-chave relevante → identificar no GSC qual página já ranqueia
5. Ajuste mínimo: mover a palavra-chave para o início do texto da página
6. Solicitar indexação no GSC para acelerar reconhecimento do ajuste

**Insight central:** o maior ganho de SEO frequentemente está em *otimizar o que já existe*, não em criar conteúdo novo. Claude serve como agente de triagem de dados, não de geração de conteúdo.

**Conceito central:** [[seo-com-ia]] — documentado em 2 fontes complementares ([[brycen-wood]]: arquivos técnicos; [[daniel-socrates]]: dados GSC)

→ [[2026-04-08_daniel-socrates-seo-ia]]

## AI Side-Hustle com Ferramentas de IA Pré-construídas para Negócios Locais

([[bruno-souza]], [[2026-05-12_bruno-souza-modelo-negocio-automatizado]])

Arquétipo distinto de todos os documentados anteriormente: em vez de construir ferramentas, agentes ou SaaS, o operador se torna **especialista e revendedor de ferramentas de IA pré-construídas** para negócios locais que não as conhecem.

| Passo | Ação | Detalhe |
|-------|------|---------|
| 1 | **Escolher ferramenta** | Jasper.ai (emails), Smartlead.ai (follow-ups), Reclaim.ai (agendamentos), Claid.ai (fotos de produto) |
| 2 | **Aprender em 1–2h** | A maioria das ferramentas é simples — master suficiente para cobrar premium |
| 3 | **Prospectar negócios locais** | Gyms, spas, restaurantes — conhecem pouco de IA, alto potencial de automação de tarefas repetitivas |
| 4 | **Usar LLM para simular dores do cliente** | Prompt: *"Pretend you're a burnt-out [business type] owner. What repetitive task makes you want to quit every single day?"* — resposta vira ammo de venda |
| 5 | **Ligação de 15 min → retainer** | Vender economia de tempo e dinheiro, não a tecnologia. Fee: $1–3K/mês |

**Inovação do Step 4**: primeiro exemplo documentado no wiki de usar o LLM para *simular o cliente-alvo* antes da venda — ChatGPT no papel de dono de negócio identifica suas próprias dores repetitivas. Padrão distinto de geração de conteúdo ou automação de tarefas.

> ⚠️ **Contradição com [[derek-gray]]**: Gyms são recomendados como alvo aqui, mas [[derek-gray]] os classifica como F-Tier para GMB/Maps SEO. A aparente contradição dissolve-se na diferença de serviço: aqui o produto é *implementação de ferramenta de IA* (automação de tarefas internas como agendamento e follow-up), não *ranqueamento no Google Maps*.

**Convergências**:
- Step 5 ("vender economia, não tecnologia") = convergente com [[nate-herk]] ("vender outcomes, não workflows")
- Pipeline de 5 passos = padrão recorrente documentado também em [[jordan-lee]], [[derek-gray]], [[shimin-mohammadi]]

→ [[2026-05-12_bruno-souza-modelo-negocio-automatizado]]

### Stack de Ferramentas para Criadores de Conteúdo com Claude

[[bestapps-ai]] apresenta ângulo distinto das curadoria anteriores de repos: em vez de substituição de softwares empresariais ou custo zero pessoal, aqui o foco é **produtividade de criadores de conteúdo de mídias sociais** usando Claude + 5 repos open-source.

| Repositório | Problema que resolve | Diferencial |
|-------------|---------------------|-------------|
| Firecrawl | Alimentar Claude com dados reais da web | API de scraping escalável — concorrentes, artigos, lançamentos |
| Superpowers (`obra/superpowers`) | Claude "esquece" entre tarefas em sessões longas | Encadeia 6+ tarefas em um único prompt sem perder o plot |
| Remotion (`remotion-dev/skills`) | Produção de vídeo requer CapCut/After Effects | Prompt → código → MP4 sem editor de vídeo |
| Agent Browser (`vercel-labs/agent-browser`) | Tarefas web repetitivas exigem presença humana | Agente opera Chrome real em background |
| Claude Blog | Escrita IA soa genérica | Rubric de 100 pontos como filtro automático — "você para de receber lixo" |

**Insight de arquitetura**: Claude Blog introduz o padrão de auto-avaliação antes de entregar — o agente escreve + aplica rubric + ajusta antes de mostrar ao criador. Diferente de edição pós-geração.

**Convergências**:
- Superpowers resolve context rot via terminal — análogo ao session handoff de [[nate-herk]] mas sem estratégia de prompt
- Agent Browser (Vercel Labs) aparece no ecossistema Claude como par do `find-skills` documentado por [[pabloinpublic]]

→ [[2026-05-28_bestapps-5-repos-potencializam-claude]]

### Postiz: infraestrutura open-source de distribuição de conteúdo para agentes

([[ask-gpts]], [[2026-05-28_ask-gpts-postiz-social-media]])

[[postiz]] é a primeira ferramenta de **gestão e distribuição de mídias sociais** documentada no wiki — complementa o stack de criação de conteúdo do [[bestapps-ai]] (Firecrawl para dados, Remotion para vídeo, Claude Blog para escrita) com uma camada de **agendamento e publicação cross-platform**:

| Funcionalidade | Detalhe |
|---------------|---------|
| 30+ plataformas | X, LinkedIn, Instagram, TikTok, Threads, Reddit, YouTube, Discord, Bluesky e mais |
| AI captions | Geração automática de legendas por IA |
| Agent CLI | Linha de comando para integração com agentes de IA |
| Public API | Integrável com qualquer pipeline externo |
| [[n8n]] / Make.com | Conexão nativa com plataformas de automação |
| Self-hosted | Sem taxas mensais; alternativa ao Buffer/Hootsuite/Sprout Social |

**Modelo futuro documentado**: pipeline onde Claude escreve, outro agente agenda, outro analisa desempenho, outro otimiza — o Postiz como camada de distribuição de um sistema multi-agente de conteúdo gerenciado por IA.

**Extensão do padrão open-source**: terceira grande categoria de SaaS substituída por self-host, após [[n8n]] (automação de workflows) e [[ollama]] (LLMs locais) — agora expandindo para gestão de redes sociais.

→ [[2026-05-28_ask-gpts-postiz-social-media]]

## Playbook YC para Startups Nativas de IA (Diana Hu)

([[founded-ceo]], [[2026-05-28_founded-ceo-yc-startup-ia]])

[[diana-hu]], General Partner do [[y-combinator]], publicou o playbook mais referenciado de 2026 para founders construindo empresas nativas de IA. A tese central: **IA não é ferramenta, é o sistema operacional da empresa**.

| # | Princípio | Descrição |
|---|-----------|-----------|
| 1 | **AI as Operating System** | Todo workflow, decisão e processo flui por uma camada inteligente. Uma pessoa certa com IA constrói o que antes exigia uma equipe |
| 2 | **Closed loops everywhere** | Open loop (decidir → executar → esquecer) → closed loop (monitorar output continuamente → ajustar processo → atingir objetivo). Sistema auto-regulado |
| 3 | **No more human middleware** | Hierarquias de gestão clássicas eliminadas. Objetivo: pouca ou nenhuma camada humana entre decisão e execução |
| 4 | **Three employee archetypes** (per [[jack-dorsey]]) | IC/builder-operator (executa e constrói), DRI (Directly Responsible Individual — dono de um resultado), AI founder (orquestra agentes como equipe) |
| 5 | **Token-max, not headcount-max** | Maximizar tokens em vez de headcount — equipes enxutas amplificadas por IA |
| 6 | **Early-stage advantage** | Sem sistemas legados: startups adotam IA nativa integralmente, enquanto incumbentes ficam presos a tech debt |

> "Build something people want. AI helps you build it faster."

**Contraste com [[adoção-empresarial-de-ia]]**: o Stanford DEL estuda como grandes organizações *superam resistências internas* para adotar IA; o YC parte do zero e defende *eliminar de vez* as estruturas que geram essa resistência. São dois playbooks para fases diferentes: greenfield (YC) vs. incumbente (Stanford).

**"Token-max, not headcount-max"** é o primeiro princípio prescritivo no wiki que trata tokens como fator de produção substituto de pessoas — convergente com os dados do Stanford (45% reduzem headcount), mas com intenção declarada, não observação empírica.

→ [[2026-05-28_founded-ceo-yc-startup-ia]]

## YC Request for Startups 2026: Mapa de Setores com Alto Potencial

([[business-bulls]], [[2026-05-29_business-bulls-ai-yc-setores-2026]])

Complemento ao playbook operacional de [[diana-hu]] — enquanto aquele descreve *como* construir uma AI-native company, esta lista do YC especifica *onde* construir para atingir escala de bilhões. O YC enquadra a lista como "blueprint para a próxima onda de startups", não como previsão de tendência.

| Setor | Aplicação de IA | Por que o YC quer |
|-------|----------------|------------------|
| **Agricultura** | IA + robótica + biologia para reduzir pesticidas | Mercado enorme, software sub-penetrado, impacto climático |
| **Serviços Nativos de IA** | Corretagem de seguros, administração de saúde operadas inteiramente por IA | IA como modelo operacional, não ferramenta auxiliar |
| **Medicina Personalizada** | Agentes para diagnóstico + protocolo + acompanhamento por dados do paciente | Saúde é o maior mercado de serviços; personalização ainda é cara |
| **Cérebro da Empresa** | Extração de conhecimento tácito de orgs em mapa vivo consultável | Substitui gestão de conhecimento estática; ecoa [[agentes-ia]] |
| **Defesa Antidrone** | Software de detecção e neutralização de enxames | Demanda crescente, poucos players de software especializado |
| **Interfaces Dinâmicas** | SaaS personalizável pelo usuário final sem código | Elimina barreira entre usuário e produto |
| **Eletrônicos no Espaço** | Chips otimizados para condições extremas de espaço | Infraestrutura para o setor de New Space |
| **Cadeia de Suprimentos de Hardware** | Otimização de ciclo de produção industrial | Deep-tech com mercado grande e pouca competição de software |

**Insight editorial**: o YC está sinalizando setores "hard" (defesa, espaço, hardware, agro) que tipicamente ficam de fora do conteúdo de Instagram sobre IA — extensão do escopo habitual do wiki para além de SaaS e serviços digitais. "Empresas de Serviços Nativos de IA" é a materialização mais concreta do arquétipo documentado acima — vai além de "usar IA para operar um serviço" para "IA é o modelo de negócio do serviço".

→ [[2026-05-29_business-bulls-ai-yc-setores-2026]]

## Arquétipos de negócio com IA mapeados

| Arquétipo | Descrição | Fonte principal |
|-----------|-----------|----------------|
| **Consultoria estratégica** | 7 prompts para análise de mercado + oferta + escalonamento | [[evolving-ai]], [[business-bulls]] |
| **Infoprodutos nativos de IA** | 5 modelos (eBook, YouTube narrado, newsletter, curso, AIaaS WhatsApp) | [[bruno-wambier]] |
| **Mini web app + Instagram** | Produto SaaS focado, distribuição 100% social | [[luna-vega]] |
| **AI Agency** | Agência automatiza outras empresas com IA | [[paul-hilse]] (via Martell/Ottley) |
| **Stack de skills (founder solo)** | 5 skills open-source cobrindo ads, conversão, social, community e SEO | [[paras-madan]] |
| **Bootstrap SaaS + distribuição sequencial** | Reddit hand-to-hand → Programmatic SEO → $3M ARR | [[starter-story]] (case Joseph) |
| **GMB Optimization Agency** | 8 prompts para agência de SEO local — retainers $500–$1K/mês, alvo #6–20 Maps | [[derek-gray]] |
| **AI Sales Agency** | 3 agentes (SDR + Analisador + Consultor) cobrem todo o funil de vendas — $3K/cliente, sem código | [[jordan-lee]] |
| **One-Person Business (Dan Koe model)** | 5 prompts: ideia → oferta-transformação → conteúdo → vendas autônomas → escalar sem equipe | [[ai-fied]] (via [[dan-koe]]) |
| **Freelance + Day Rate + Desafio Pago** | 5 templates com placeholders para monetizar skill existente em dias/semanas; day rate: $1K/dia com IA | [[laura-anderson]] |
| **Amazon KDP — Low-content Digital Products** | Sistema de 4 passos: pesquisa de nicho (Helium 10) → conteúdo IA (Claude/ChatGPT + geradores de imagem) → capa (Canva) → upload KDP. Zero supply chain, royalties passivos. Case: $21.626/30 dias, 1 livro | [[drew-huibregtse]] |
| **Amazon FBA com IA** | 5 prompts para lançar produto físico na Amazon: produto → fabricante → marca → listing SEO → plano de lançamento | [[shimin-mohammadi]] |
| **White-label SaaS** | Fork de repo open-source estabelecido → self-host → branding → vender acesso como SaaS recorrente. Referências: Cal.com ($5M ARR), Ghost (100% margem), n8n ($14M captados) | [[harish-bhatt]] |
| **Solo Founder com Managed Agents** | 7 passos sem código para $10K/mês: UMA tarefa → JD detalhada → Claude Desktop → MCP (Slack/Drive/Gmail) → testar → agendar → empilhar 3 agentes. O stack encadeado é o produto; roda na nuvem da Anthropic. Contexto: aposta Dario Amodei — empresa de $1B por uma pessoa até fim de 2026 | [[artificial-intelligence-business]] |
| **AI Side-Hustle com Ferramentas Pré-construídas** | Escolher ferramenta de IA existente (Jasper, Smartlead, Reclaim, Claid) → aprender em 1–2h → prospectar negócios locais → simular dores do cliente com LLM → retainer $1–3K/mês. Sem código, sem desenvolvimento próprio | [[bruno-souza]] |
| **Startup AI-Native (YC model)** | Empresa construída com IA como OS: closed loops em todos os processos, zero middleware humano, 3 arquétipos de funcionário (IC, DRI, AI founder), token-max em vez de headcount-max | [[founded-ceo]] (via [[diana-hu]] / [[y-combinator]]) |

## OpenWA: API WhatsApp auto-hospedada — 9ª confirmação do padrão open-source

([[marc-kaz]], [[2026-06-14_marc-kaz-openwa-api-whatsapp]])

[[openwa]] é a 9ª confirmação independente do padrão "repos open-source substituem SaaS pago" — desta vez no canal de comunicação **WhatsApp**, o principal canal de mensageria do Brasil e de outros mercados emergentes.

| Dimensão | OpenWA (open-source) | API oficial WhatsApp Business |
|----------|---------------------|-------------------------------|
| Custo por mensagem | $0 (self-hosted) | Cobrado por mensagem/conversa |
| Contas simultâneas | Ilimitadas por instância | Limitado por tier de plano |
| Deploy | `docker run` (um comando) | Configuração via Meta for Business |
| Customização | Backend plugável, MIT | API fechada sem customização |
| Audit logs | Incluídos | Dependem do plano |

**Relevância para arquétipos de negócio já documentados**:
- [[bruno-wambier]] menciona "agente de WhatsApp como AIaaS a R$297/mês" — o OpenWA viabiliza esse arquétipo a custo zero de API
- Combinado com [[agentes-ia]] (REST API + Webhooks), permite pipelines de outreach de leads via WhatsApp como extensão natural dos Métodos 1–5 de [[geração-de-leads-com-ia]]
- Potencial de automação: onboarding de clientes, follow-ups de vendas, notificações de agentes financeiros ([[finanças-com-ia]])

**9ª confirmação do padrão** (anterior: [[harish-bhatt]] → SaaS branco; [[today-in-ai]] → SaaS branco; [[harish-bhatt]] → custo zero; [[growai]] → monetização direta; [[bestapps-ai]] → cinco dígitos; [[cooper-simson]] → $6.5K/mês; [[stics-ai]] → execução > descoberta; [[pedro-mallet]] → CRM/Salesforce): cada fonte traz um novo **domínio de software** coberto por repositório open-source. OpenWA expande para **comunicação corporativa via mensageria instantânea**.

→ [[2026-06-14_marc-kaz-openwa-api-whatsapp]]

## 5 repos GitHub de @Ibra AI — 10ª confirmação, expansão para voz e scraping social

([[ibra-ai]], [[2026-08-21_ibra-ai-5-repos-github-substitutos]])

Reel curto (69s) no mesmo template consolidado — "N repos GitHub substituem SaaS pago" — com CTA de comentário para captura de lead, idêntico ao de [[growai]] e [[paras-madan]]:

| Repositório | Substitui | Domínio |
|-------------|-----------|---------|
| [[all20]] | Salesforce | CRM (2ª confirmação do arquétipo, após [[pedro-mallet]]) |
| [[voicebox]] | ElevenLabs | Text-to-speech e clonagem de voz — **domínio novo no wiki** |
| [[crawl4ai]] | [[apify]] | Scraping avançado (Reddit, LinkedIn) — **primeira comparação direta com Apify** |
| [[nocodb]] | Airtable | Banco de dados inteligente |
| [[opendesign]] | Modelos de design por IA | Design generativo |

**Duas expansões de domínio**: (1) **voz/TTS** — Voicebox complementa o [[whisper]] já documentado (speech-to-text), fechando o pipeline bidirecional de áudio a custo zero; (2) **scraping como substituto do Apify** — primeira vez que um repo open-source é posicionado como concorrente direto de uma ferramenta paga já usada nos pipelines de [[geração-de-leads-com-ia]] ([[hudson-brendon]], [[lucas-garcia-pit]], [[arshman-khalid]]).

**10ª confirmação independente do padrão** "repos open-source substituem SaaS pago" (após [[paras-madan]], [[bestapps-ai]], [[growai]], [[harish-bhatt]] ×2, [[today-in-ai]], [[cooper-simson]], [[stics-ai]], [[pedro-mallet]], [[marc-kaz]]).

→ [[2026-08-21_ibra-ai-5-repos-github-substitutos]]

### 11ª confirmação + dois arquétipos de produto novos: landing page 3D e vídeo vertical automático

[[neeraj-chemburkar]] confirma o padrão pela 11ª vez, com enquadramento "Claude skill folder" em vez de "repo" — e traz dois arquétipos de produto vendável ainda não catalogados no wiki:

- **[[scroll-world]]** — gera uma landing page com "mundo 3D" navegável por scroll para uma marca; ~$27 em créditos de vídeo por página de 6 cenas, 100% IA. Primeiro caso no wiki de página de vendas como *experiência 3D gerada automaticamente*, não só copy/design 2D.
- **[[moneyprinterturbo]]** — pipeline completo texto→roteiro→voz→legendas→publicação (TikTok/YouTube) a partir de um tópico. Confirma o padrão de vídeo automatizado monetizável já visto com Hyperframes ([[growai]], [[cooper-simson]]), agora com 116.387 estrelas e crescimento de 10.647/semana no momento da captura.
- **[[cap]]** — mais uma confirmação do arquétipo "self-host substitui SaaS por assento" (Loom), reforçando o padrão já visto com Cal.com/Calendly, Plausible/GA, Ghost/Substack.

→ [[2026-08-26_neeraj-chemburkar-10-skills-claude]]

### 12ª confirmação — meta-listas e catálogos como nova camada do padrão

[[wesley-lemes]] confirma o padrão pela 12ª vez, mas com uma diferença estrutural: em vez de curar ferramentas individuais, três dos nove repositórios apresentados são **catálogos de descoberta** — um nível de abstração acima do padrão usual:

| Repositório | Tipo | Função |
|-------------|------|--------|
| [[awesome]] | Meta-lista | Índice de todas as outras "awesome lists" do GitHub |
| [[public-apis]] | Catálogo de APIs | 1.400+ APIs gratuitas em 50 categorias |
| [[free-for-dev]] | Catálogo de serviços | Centenas de tiers gratuitos permanentes, sem cartão |
| [[scrapling]] | Ferramenta | Scraping indetectável com bypass Cloudflare — substitui API de $300/mês |
| [[langflow]] | Ferramenta low-code | Builder visual de agentes/RAG, publicável como servidor MCP |
| [[awesome-mcp-servers]] | Catálogo de MCPs | Milhares de servidores MCP para plugar agentes em qualquer sistema |
| [[awesome-llm-apps]] | Catálogo de implementações | 100+ agentes e apps RAG prontos com código completo |
| [[ollama]] | Ferramenta | 3ª confirmação — IA local sem custo de API |
| [[opendesign]] | Ferramenta | 2ª confirmação — design generativo open-source |

**Distinção do padrão anterior**: as 11 confirmações anteriores documentam repositórios que *substituem uma ferramenta paga específica* (CRM, TTS, scraping individual). Aqui, [[awesome]], [[public-apis]] e [[free-for-dev]] substituem o *processo de descoberta* em si — em vez de encontrar um repo que resolve um problema, o operador encontra um catálogo que aponta para centenas de soluções de uma vez. Reduz a fricção de pesquisa que precede qualquer um dos arquétipos de negócio já mapeados nesta página.

**Convergência**: [[langflow]] publicável diretamente como servidor MCP conecta este ângulo ao ecossistema de descoberta de [[smithery]] (marketplace de Claude Skills/MCPs) e ao catálogo aberto [[awesome-mcp-servers]] — dois modelos de curadoria (comercial vs. comunitário) cobrindo o mesmo espaço.

→ [[2026-08-30_wesley-lemes-repos-github-economia]]

## GMB Optimization Agency: stack de 5 ferramentas explícito (6ª fonte de Derek & Dakota Gray)

([[derek-gray]], [[2026-09-19_derek-dakota-gray-google-maps-ia-tools]])

8 dias após o carrossel de hype "GPT-6 Astra" ([[2026-09-11_derek-dakota-gray-gpt6-astra]]), a mesma dupla publica uma versão operacional da mesma oferta — trocando o gancho de IA milagrosa por uma lista de 5 ferramentas concretas do funil GMB:

| Ordem | Ferramenta | Função no funil |
|-------|-----------|------------------|
| 1 | [[gs-location-changer]] | Prospecção remota — checa ranking do Google de qualquer localização |
| 2 | [[google-maps]] | Lead sourcing — negócios fora do top 3 ou pagando Google Ads |
| 3 | [[loom]] | Pitch assíncrono — vídeo de 2min substitui cold calling |
| 4 | [[search-atlas]] | Execução — otimização de GBP (posts, keywords, avaliações) |
| 5 | [[stripe]] | Cobrança recorrente automatizada |

"GPT-Astra" reaparece, mas em papel secundário de upsell (sites, dashboards, conteúdo) — não como motor central, diferente do enquadramento da fonte anterior. As métricas de prova social ($52.6K/mês, 129 clientes, 840 famílias) são **idênticas** às da fonte de 2026-09-11, sem progressão temporal real — confirma a leitura crítica já registrada em [[derek-gray]] de que os números são material promocional reciclado, não série temporal auditada.

→ [[2026-09-19_derek-dakota-gray-google-maps-ia-tools]]

## Livros de colorir no KDP: 4ª fonte, com expectativa rebaixada

[[2026-12-10_livros-de-colorir-kdp-chatgpt-capafy]] repete o pipeline de produto de baixo conteúdo no [[amazon-kdp]] (história no ChatGPT, páginas por ferramenta dedicada, publicação sob demanda), mas afirma que o resultado é renda extra e não fortuna. Serve de contrapeso aos números de faturamento das fontes de [[drew-huibregtse]]; nenhuma das alegações é verificada.

## Fontes

- [[2026-09-19_derek-dakota-gray-google-maps-ia-tools]]
- [[2026-08-30_wesley-lemes-repos-github-economia]]
- [[2026-08-26_neeraj-chemburkar-10-skills-claude]]
- [[2026-09-11_derek-dakota-gray-gpt6-astra]]
- [[2026-08-21_ibra-ai-5-repos-github-substitutos]]
- [[2026-06-14_marc-kaz-openwa-api-whatsapp]]
- [[2026-05-29_business-bulls-ai-yc-setores-2026]]
- [[2026-05-29_prakash-kumar-founder-thinking-mode]]
- [[2026-05-28_founded-ceo-yc-startup-ia]]
- [[2026-05-28_ask-gpts-postiz-social-media]]
- [[2026-05-28_bestapps-5-repos-potencializam-claude]]
- [[2026-05-21_harish-bhatt-repos-ilegais]]
- [[2026-04-08_daniel-socrates-seo-ia]]
- [[2026-05-15_ai-business-empresa-1b-agentes]]
- [[2026-05-16_harish-bhatt-repos-renda-passiva]]
- [[2026-05-11_derek-gray-setores-tier-agentes-ia]]
- [[2026-05-08_growai-10-ferramentas-gratuitas]]
- [[2026-05-09_derek-gray-google-maps-claude-monetizacao]]
- [[2026-05-03_nate-herk-6-habilidades-claude-code]]
- [[2026-04-30_ai-fied-dan-koe-negocio-solo]]
- [[2026-05-01_bestapps-ferramentas-open-source]]
- [[2026-04-30_paras-madan-repos-monetizacao]]
- [[2026-04-15_jordan-lee-vendas-sistema-ia]]
- [[2026-04-30_your-ai-compass-7-prompts-agencia-ia]]
- [[2026-04-01_claude-fundador-startup-7-prompts]]
- [[2026-04-20_claude-ceo-7-prompts]]
- [[2026-04-07_5-negocios-automatizados-ia]]
- [[2026-04-17_mini-web-app-claude]]
- [[2026-04-22_7-youtubers-ia]]
- [[2026-04-18_paras-madan-top5-skills-founders]]
- [[2026-04-23_harry-validacao-startup-paul-graham]]
- [[2026-04-22_starter-story-joseph-3m-arr]]
- [[2026-04-05_derek-gray-renda-recorrente-google-maps]]
- [[2026-04-26_laura-anderson-prompts-renda-rapida]]
- [[2026-05-09_shimin-mohammadi-amazon-claude]]
- [[2026-04-23_drew-huibregtse-sistema-amazon-kdp]]
- [[2026-05-09_drew-huibregtse-amazon-kdp]]
- [[2026-05-24_hasan-toor-modelos-ia-offline]]
- [[2026-05-12_bruno-souza-modelo-negocio-automatizado]]
- [[2026-06-01_cooper-simson-7-repos-substituem-saas]]
- [[2026-06-07_stics-ai-10-repos-renda-passiva]]
- [[2026-12-10_livros-de-colorir-kdp-chatgpt-capafy]]

## Negócio sobre código aberto (2026-12-27)

Revender um app open source, se a licença permitir.

- [[2026-12-26_lucas-valente-opengym-app-treino]]

## Vídeos curtos como distribuição (2026-12-28)

Formatos validados, leitura de retenção, trial reels e funil atenção/venda.

- [[2026-12-23_nic-mauro-metodo-viral-mckeaveney-claude]]

## Cartão de fidelidade white label (2026-12-29)

Revenda white label com assinatura mensal para negócios locais. Sem uso de IA no post; alegações não verificadas. Ver [[2026-12-29_revenda-cartao-fidelidade-digital]].
