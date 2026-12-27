---
title: "Otimização de Tokens no Claude"
type: concept
tags: [tokens, otimização, claude, pdf, markdown, contexto, modelo, sessão, context-rot, mcp, api, y-combinator]
source_count: 17
last_updated: 2026-12-27
---

# Otimização de Tokens no Claude

> **Fontes:** 3 | **Domínio:** Eficiência no uso de LLMs

## Por que importa

O número de tokens consumidos por sessão determina quanto você consegue fazer antes de atingir os limites do Claude. É uma das principais dores dos power users — e o tema mais recorrente no wiki até agora (3 fontes independentes).

## Técnicas documentadas

### 1. Pré-processamento de documentos
**Problema:** PDFs enviados diretamente ao Claude fazem o modelo ler o arquivo completo → alto consumo de tokens.

**Soluções:**
- **[[markitdown]]** (Microsoft) — converte PDF, Word, Excel, PPT, áudio, vídeo para Markdown limpo antes de enviar ao Claude ([[rafael-brandao]])
- **Modelo intermediário barato** — processar com Haiku/GPT-4o mini usando prompt de compressão ([[evolving-ai]], Hack #4)

### 2. Prompts concisos (Método "Caveman")
Usar um prompt de sistema que proíbe linguagem de preenchimento: sem "I'd be happy to", sem recapitulações, sem artigos desnecessários.
→ Redução de 30-50% nos tokens de output ([[evolving-ai]], Hack #1)

### 3. Escolha inteligente de modelo
| Modelo | Custo relativo | Melhor para |
|--------|---------------|-------------|
| Haiku | Baixo | Tarefas simples, alto volume |
| Sonnet | Médio | Código, análise, Q&A geral |
| Opus | ~5x Sonnet | Arquitetura complexa, debugging profundo |

([[evolving-ai]], Hack #3)

### 4. Code Review Graph
Para projetos de código: tool que usa Tree-sitter para mapear a estrutura e fazer o Claude ler apenas arquivos afetados pela mudança.
→ 8x menos tokens em revisões, até 49x em monorepos ([[evolving-ai]], Hack #2)

### 5. Compactação de contexto (`/compact`)
Para sessões longas: o comando built-in `/compact` comprime o histórico da sessão sem perder a intenção original, permitindo continuar no mesmo chat. Deve ser usado **proativamente**, não apenas quando o contexto estourar.
([[sal-shirgaleev]], [[2026-04-22_sal-shirgaleev-5-comandos-claude]])

> Anteriormente documentado como "Compact Skill" em [[evolving-ai]] (Hack #6 de [[2026-04-18_7-hacks-tokens-claude]]): variante manual via prompt de resumo. O comando `/compact` é a versão built-in equivalente.

### 6. Timing da sessão
- Abrir a janela de uso apenas quando pronto para trabalhar
- Concentrar trabalho pesado na primeira metade da janela
- Evitar horários de pico (dias úteis no horário comercial)

([[evolving-ai]], Hacks #5 e #7)

### 7. Grafo de conhecimento (Graphify)
Instalar [[graphify]] no workspace do Claude Code: a ferramenta escaneia todos os arquivos e constrói um grafo estruturado. Adicionar ao CLAUDE.md a instrução de consultar o grafo antes de ler arquivos brutos.
→ Redução de 20.000 → 280 tokens/sessão (**71,5x menos**) ([[marc-cleroux]])

Técnica baseada no sistema de [[andrej-karpathy]] (ex-OpenAI/Tesla). Visualização possível via [[obsidian]] graph view.

> **Atualização ([[neeraj-chemburkar]], [[2026-08-26_neeraj-chemburkar-10-skills-claude]])**: 110.416 estrelas no GitHub, **apoiado pelo Y Combinator** — primeiro dado de apoio institucional (não só tração open-source orgânica) documentado para esta técnica. Também analisa 37 idiomas localmente a custo $0.

### 8. Mecânica real dos tokens — custo exponencial
([[nate-herk]], [[2026-04-20_nate-herk-gerenciar-limites-sessao]])

- Cada mensagem faz o Claude **reler toda a conversa** desde o início — custo compõe, não soma
- Mensagem 1 = ~500 tokens; Mensagem 30 = ~15.500 tokens (31x mais)
- Análise de 100+ msgs por um desenvolvedor: **98,5% dos tokens foram gastos relendo histórico**
- Sessões frescas já consomem overhead: [[claude-code]] pode partir de 62.000 tokens antes do primeiro prompt (CLAUDE.md + MCPs + skills)

### 9. Context rot — degradação progressiva de qualidade
([[nate-herk]], [[2026-04-20_nate-herk-gerenciar-limites-sessao]])

- À medida que a sessão cresce, a atenção do modelo se dispersa e a qualidade degrada
- **Dados**: acurácia de recuperação cai de 92% (256k tokens) → 78% (1M tokens)
- Sintomas: edição de arquivos sem leitura, contradições, respostas vagas
- Implicação: sessões longas custam mais E produzem pior output — o problema é duplo
- Análise de 18.000 thinking blocks / 7.000 sessões: profundidade de thinking caiu 67% com sessões mais longas; "edit without reading" foi de 6% → 34%

### 10. Compactação manual vs. automática
([[nate-herk]], [[2026-04-20_nate-herk-gerenciar-limites-sessao]])

> ⚠️ Complementa (e amplia) a Técnica #5 (compactação com `/compact`)

| Tipo | Quando dispara | Resultado |
|------|---------------|-----------|
| Auto compaction | 95% da janela | Retém 20-30% dos detalhes; dispara no pico do context rot |
| `/compact` | Manual | Resume o histórico, melhor que auto mas ainda perde contexto |
| Session handoff (Nate) | ~12% da janela (120k/1M) | Resumo controlado + `/clear` + nova sessão com handoff = melhor qualidade |

**Método session handoff:**
1. Pedir ao Claude: *"Give me a full summary of everything we've done and current status"*
2. Copiar o resumo
3. `/clear` — janela completamente fresca
4. Colar o resumo e continuar

[[nate-herk]] construiu uma skill `/session handoff` que automatiza esse processo e gera um output estruturado com: decisões bloqueadas, arquivos-chave, estado atual e perguntas abertas.

> Divergência registrada: [[sal-shirgaleev]] recomenda `/compact` como boa prática; [[nate-herk]] diz que abandonou `/compact` em favor do session handoff manual. Ambas são válidas — a diferença é o nível de controle sobre o que é preservado.

### 11. /rewind — voltar no tempo e limpar contexto
([[nate-herk]], [[2026-04-20_nate-herk-gerenciar-limites-sessao]])

- `/re` (double ESC ou comando): pula para qualquer mensagem anterior e descarta tudo depois
- Inclui opção "summarize from here" para criar handoff note a partir daquele ponto
- Prática recomendada pela Anthropic: usar após tentativas falhas em vez de deixar código errado no contexto

### 12. /btw — perguntas laterais sem poluir o contexto
([[nate-herk]], [[2026-04-20_nate-herk-gerenciar-limites-sessao]])

- `/btw` abre overlay para perguntas rápidas que **não entram no histórico da sessão**
- Mantém o contexto principal limpo enquanto resolve dúvidas pontuais

### 13. Regra dos 0-20% (Prime Time)
([[nate-herk]], [[2026-04-20_nate-herk-gerenciar-limites-sessao]])

- Os primeiros 20% da sessão têm melhor performance: CLAUDE.md fresco, sem context rot
- [[nate-herk]] usa 120k tokens como limite pessoal no Opus (1M ctx) e reinicia via session handoff
- Um usuário foi de $345/mês → $42.000/mês apenas por maus hábitos de contexto (sem aumento de output quality)

### 14. API endpoints vs MCP servers — eficiência por escopo

([[nate-herk]], [[2026-04-27_nate-herk-32-hacks-claude-code]])

MCP servers carregam *todas* as definições de tools no contexto — independente de quantas serão usadas. Para projetos com escopo limitado, isso é desperdício:
- Se só precisa ler um banco do Notion: hardcodar o endpoint direto em vez de carregar todas as operações do MCP do Notion
- Economia significativa de tokens quando apenas 1 das N operações disponíveis é necessária
- Regra: MCP quando precisar de múltiplas operações; endpoint direto quando o escopo for um único acesso

### 15. Compact em ~60% com especificação do que preservar

([[nate-herk]], [[2026-04-27_nate-herk-32-hacks-claude-code]])

> ⚠️ Complementa e refina as Técnicas #5 e #10 (compactação manual vs automática)

- Usar `/compact` quando o contexto atingir **~60%** — não esperar estourar ou chegar em 95%
- Diferencial: especificar o que preservar: `"/compact, mas mantém todas as decisões de integração de API e o schema de banco"`
- Para troca de tarefa completa: usar `/clear` em vez de `/compact` (CLAUDE.md e arquivos persistem mesmo após clear)

### 16. CLAUDE.md routing para arquivos externos

([[nate-herk]], [[2026-04-27_nate-herk-32-hacks-claude-code]])

Manter CLAUDE.md lean (150–200 linhas) enquanto ainda disponibiliza contexto rico:
- Ao invés de colocar style guide, business context e ref docs no CLAUDE.md, **apontar para arquivos separados**
- Claude sabe *onde buscar* sem *carregar* tudo no contexto de toda sessão
- Distinção: system prompt (CLAUDE.md) carrega a cada sessão; arquivos externos só quando explicitamente consultados

### 17. Context-mode: 98% de redução cross-platform

([[paras-madan]], [[2026-04-30_paras-madan-repos-monetizacao]]) — **confirmado por [[bestapps-ai]], [[2026-05-01_bestapps-ferramentas-open-source]]** — **3ª confirmação: [[growai]], [[2026-05-08_growai-10-ferramentas-gratuitas]]**

Repositório open-source (`mksglu/context-mode`, 11k⭐) projetado para agentes de IA:
- Reduz em **98%** o contexto necessário — agentes processam dados sem acumular tokens desnecessários
- **200x mais barato** por chamada de ferramenta — intercepta cada tool call e otimiza o payload
- **Agentes Claude Code realizam 6x mais por sessão** sem atingir limites (dado exclusivo da fonte bestapps)
- Sessões que antes duravam 30 min agora chegam a 3 horas
- Persiste o estado de trabalho entre sessões — sem reconfiguração a cada reinício
- Funciona em **14 plataformas** incluindo Claude Code e Gemini CLI, sem configuração adicional
- Setup: `npm install && npm start # context-mode`

> Complementa a Técnica #7 ([[graphify]]: 71,5x menos tokens) e as Técnicas #8-16 de [[nate-herk]]: enquanto aquelas são estratégias de gerenciamento de sessão, `context-mode` é uma camada de infraestrutura cross-platform — a redução é aplicada automaticamente à medida que o agente executa.

### 18. Claude Mem — memória cross-session automática

([[nate-herk]], [[2026-05-03_nate-herk-6-habilidades-claude-code]])

Enquanto as Técnicas #8–16 gerenciam tokens *dentro* de uma sessão, o Claude Mem elimina o **custo de startup** de cada nova sessão.

- Problema: re-explicar o projeto na abertura de cada sessão custa ~10 min e milhares de tokens
- Solução: Claude Mem hookaça no ciclo de vida da sessão, captura automaticamente edições, decisões, bugs e comandos → comprime em resumos semânticos → SQLite local com busca vetorial
- Recuperação em 3 camadas (index compacto → timeline → detalhes): 10x menos tokens vs. dump completo no início
- Auto-gera e atualiza arquivos `CLAUDE.md` por pasta enquanto você codifica
- Distinção vs. Graphify (#7): Graphify mapeia *arquivos e relações* do workspace (grafo estático); Claude Mem captura *eventos e decisões* da sessão (memória episódica dinâmica)
- Instalação: `/plugin marketplace add thedotmack/claude-mem` + `/plugin install claude-mem` (NÃO rodar `npm install` — hooks não registram)

### 19. Ruflo — roteamento automático de modelo por complexidade de task

([[duncan-rogoff]], [[2026-05-03_duncan-rogoff-ruflo-claude-code]])

A camada de orquestração [[ruflo]] (`ruvnet/ruflo`) implementa automaticamente o princípio da Técnica #3 (escolha inteligente de modelo) — mas sem intervenção manual do desenvolvedor:

- Lê a complexidade do task em tempo real e roteia para o modelo mais adequado
- Tasks simples → modelos baratos; tasks complexas → modelos poderosos
- Redução declarada de **até 50% nos custos de tokens**; extensão de **até 250% no uso por sessão**

> Diferente das Técnicas #3–#18, que exigem que o dev tome decisões manuais sobre modelo, compactação ou handoff, o Ruflo é a primeira solução do wiki onde o roteamento de modelo é **totalmente automatizado por infraestrutura externa** — sem configuração por task.

## Princípio unificador

> "The clearer and tighter your input, the less work Claude has to do, and the longer your session lasts before you hit a wall." — @Evolving AI

> "The 1 million token window is insurance, not a goal to fill." — @Nate Herk

## Complemento: CLI gerada sob demanda em vez de MCP ([[cli-anything]])

[[2026-12-03_well-pires-cli-anything-claude-code]] reforça a técnica 14: um servidor MCP carrega todas as definições de ferramentas no contexto, enquanto uma CLI só entra quando o agente a chama. O repositório [[cli-anything]] faz o próprio Claude Code gerar essa CLI para aplicativos sem conector. O ganho é alegado pelo autor, sem medição.

## Fontes

- [[2026-08-26_neeraj-chemburkar-10-skills-claude]]
- [[2026-05-08_growai-10-ferramentas-gratuitas]]
- [[2026-05-01_bestapps-ferramentas-open-source]]
- [[2026-04-30_paras-madan-repos-monetizacao]]
- [[2026-04-11_tokens-markdown]]
- [[2026-04-18_7-hacks-tokens-claude]]
- [[2026-04-11_transformacao-linkedin-ia]] (indiretamente — prompts concisos)
- [[2026-04-12_graphify-memoria-infinita-claude]]
- [[2026-04-22_sal-shirgaleev-5-comandos-claude]]
- [[2026-04-20_nate-herk-gerenciar-limites-sessao]]
- [[2026-04-27_nate-herk-32-hacks-claude-code]]
- [[2026-05-03_nate-herk-6-habilidades-claude-code]]
- [[2026-12-03_well-pires-cli-anything-claude-code]]

## Auditoria de setup (2026-12-24)

[[2026-12-24_hamza-sghir-auditoria-setup-claude]]: prompts inchados e regras desatualizadas pioram o modelo; skill automatiza a limpeza. Alegação não verificada.

## Custo de skill de vídeo (2026-10-22)

[[2026-10-22_tunde-alao-slash-brag-video-lancamento]]: uma execução de [[slash-brag]] consumiu ~61 mil tokens de saída (~US$ 6) — exemplo de skill cara por uso.

## Menos código, menos tokens (2026-12-27)

[[ponytail]] apresentado como forma de fazer o limite durar mais.

- [[2026-12-26_louis-lee-25-plugins-claude-code]]
