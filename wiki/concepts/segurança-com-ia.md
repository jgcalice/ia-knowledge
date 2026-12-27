---
title: "Segurança com IA"
type: concept
tags: [segurança, claude-code, desenvolvimento, api, backend, supabase, osint, privacidade, shadow-ai, governança, vibecoding, red-team, investigação, pegada-digital, data-brokers, gdpr, ccpa, pré-lançamento, jurídico, front-end, local-storage, cookies, cors, csp]
source_count: 18
last_updated: 2026-12-27
---

# Segurança com IA

> Sete dimensões: (1) segurança no *desenvolvimento back-end* de apps com LLMs, (2) segurança *pessoal/digital* via ferramentas OSINT (14 ferramentas documentadas em 3 fontes), (3) segurança *empresarial/governança* (Shadow AI, infraestrutura como enabler), (4) auditoria red team pré-deploy para apps vibecoded, (5) remoção ativa de pegada digital (7 passos para apagar 99,8% da exposição online), (6) checklist jurídico-técnico pré-lançamento (GDPR/CCPA, RLS, failure-path testing, OWASP, validação server-side — "vibe coders are getting sued"), e (7) segurança no *front-end do SaaS* (env vars, LocalStorage, Session Storage, cookies HTTP-only, CORS/CSP — complemento client-side da Dimensão 1).

## Dimensão 1: Segurança no Desenvolvimento (via @Lucas Garcia Pit)

### Tese

Ferramentas de IA como Claude Code não são inerentemente inseguras — o risco está no desenvolvedor que, acelerado pela IA, pula fundamentos clássicos de segurança back-end. A velocidade de geração de código com LLMs amplia o gap entre "funciona" e "é seguro".

### Os 5 fundamentos

Documentados em [[2026-04-15_lucas-garcia-pit-seguranca-claudecode]]:

| Ponto | Prática | Por quê |
|-------|---------|---------|
| 01 | API keys no servidor, nunca no front-end | Expor no front-end = qualquer um usa sua chave |
| 02 | RLS ativo no Supabase | Sem Row Level Security, usuário A acessa dados de B |
| 03 | Lógica sensível apenas no servidor | Preço, pagamento e regras de negócio não podem vir do cliente |
| 04 | Rate limiting nas APIs | Previne abuso e ataques de negação de serviço |
| 05 | Webhooks com assinatura verificada | Valida que a requisição veio de quem diz que veio |

**Padrão subjacente**: todos os 5 pontos seguem o mesmo princípio: **nunca confiar no cliente**. É o princípio clássico de "zero trust" aplicado a apps construídos com LLMs.

---

## Dimensão 2: Segurança Digital e OSINT

### Tese

A internet expõe muito mais dados pessoais do que a maioria das pessoas percebe. Ferramentas de OSINT (Open Source Intelligence) — usadas por hackers e investigadores — estão disponíveis gratuitamente e permitem mapear a exposição de qualquer pessoa ou infraestrutura. Conhecer essas ferramentas é a primeira linha de defesa. Duas fontes brasileiras independentes documentam 12 ferramentas complementares.

### Fonte A: 7 ferramentas para auditoria pessoal de exposição (via @Gustavo Melo)

Documentadas em [[2026-04-18_gustavo-melo-ferramentas-osint]]:

| Ferramenta | Tipo | Uso defensivo |
|-----------|------|--------------|
| **ZoomEye** | Scanner de dispositivos expostos | Verificar se câmeras/dispositivos próprios estão expostos |
| **Have I Been Pwned** | Verificador de vazamentos | Saber se seus dados foram comprometidos em breaches |
| **Namecheck** | Rastreador de contas por username | Auditoria de sua própria presença em plataformas |
| **Pic2Map** | Extrator de metadados EXIF | Verificar se suas fotos expõem localização |
| **EPA** | Mapeador de contas por e-mail/telefone | Auditar quais serviços estão vinculados ao seu contato |
| **Exploding Database** | Google Dorks avançados | Verificar se arquivos próprios foram indexados indevidamente |
| **Shint Premium Work** | Agregador de dados pessoais | Verificar o que está publicamente associado ao seu CPF/e-mail |

### Fonte B: 5 ferramentas usadas por profissionais de segurança (via @sidneyrodrigobr)

Documentadas em [[2026-04-08_sidney-ferramentas-osint]]:

| Ferramenta | Tipo | Capacidade |
|-----------|------|-----------|
| **Sherlock** | Rastreador de perfis (Python, open-source) | Varre 400 redes sociais a partir de um username |
| **Maltego** | Mapeador de conexões visual | E-mail → mapa de domínios, redes sociais, servidores, localização; usado pela Polícia Federal |
| **SpiderFoot** | OSINT automatizado | Vasculha 200 fontes (leaks, WHOIS, DNS, fóruns, pastebins) → dossiê em minutos |
| **Shodan** | "Google dos dispositivos vulneráveis" | Indexa roteadores, câmeras e servidores expostos na internet |
| **Google Dorking + Intelligence X** | Busca cirúrgica avançada | Localiza planilhas, CPFs, e-mails vazados e dados indexados publicamente |

### Fonte C: 2 serviços de investigação de pessoa física (via @Gustavo Melo, post 2)

Documentados em [[2026-04-30_gustavo-melo-investigacao-pessoas]]:

| Serviço | Tipo | Dados disponíveis |
|---------|------|------------------|
| **Webmail** | Agregador de perfil pessoal ("Google das pessoas") | Redes sociais, fotos, contatos, nota de reputação, processos judiciais |
| **My7** | Background check amplo | Histórico de nomes, veículos, telefones, e-mails, dados pessoais aggregados |

**Distinção de ângulo**: Fontes A e B são voltadas a auditar a *própria* exposição (uso defensivo). A Fonte C é voltada a investigar *outras pessoas* — uso mais ambíguo eticamente. O autor reconhece a ambiguidade: "se usar pro bem ou pro mal, o problema é teu."

### Convergências entre as três fontes

- **Shodan ≈ ZoomEye**: ambos são scanners de dispositivos expostos — Gustavo usa ZoomEye, Sidney usa Shodan. Mesma categoria, ferramentas concorrentes.
- **Google Dorking ≈ Exploding Database**: a Exploding Database é construída sobre Google Dorks; Sidney nomeia a técnica diretamente. Confirmação independente de que dorks são o método padrão para indexação de dados expostos.
- **Webmail/My7 ≈ Shint Premium Work** (Fonte A): todos são agregadores de dados pessoais brasileiros — a diferença é o enquadramento (defensivo vs investigativo).
- **Princípio unificador**: todas as 14 ferramentas exploram dados *já públicos* — a novidade é a agregação e a velocidade de acesso. "O problema não é o acesso; é o uso."

---

## Dimensão 3: Segurança Empresarial — Shadow AI e infraestrutura como enabler

(Via [[stanford-digital-economy-lab]], [[2026-04-01_enterprise-ai-playbook-stanford]])

### Tese contraintuitiva

> *"Em nenhum dos casos rigorosos a segurança matou o projeto."*

Em todos os 12 casos analisados com dado completo no *Enterprise AI Playbook*, requisitos de segurança que **inicialmente bloqueavam acabaram habilitando** casos de uso impossíveis sem essa infra. **Segurança não é bloqueador — é enabler front-loaded**: alto custo no início, retorno cumulativo nos casos seguintes.

### Shadow AI — a realidade subterrânea

**Shadow AI** = uso de ferramentas IA sem aprovação de IT/security. O *AI-era equivalent* de shadow IT, com riscos amplificados.

| Indicador | Número |
|---|---|
| Funcionários que usam IA com ferramentas não-aprovadas | **70-80%** (multiple surveys) |
| Workers que usam exclusivamente ferramentas providas pelo empregador | **22%** (IBM, 2025) |
| Funcionários com Shadow AI que admitem inserir dado sensível | **57%** (TELUS Digital, 2025) |
| Custo médio de breach associado a IA | **$4.88M/incidente** (IBM, 2025) |

**Dois padrões de Shadow AI observados:**
- **Pattern A — Entusiasmo supera governança**: fabricante de semiconductors descobriu **1.500-1.600 ferramentas IA diferentes** em uso interno antes de qualquer plataforma oficial. Funcionários não eram mal-intencionados; liderança havia sinalizado "use AI" antes de qualquer plataforma existir.
- **Pattern B — Desespero supera burocracia**: hospitais — médicos adotando ambient transcription sem aprovação porque o vendor selection do hospital era lento demais.

→ **Lição**: Shadow AI é sintoma de que a política se move mais devagar que a tecnologia. **Esperar e contar com isso** é mais eficaz que tentar bloquear. Em healthcare, finance e governo, as consequências legais/regulatórias podem ser massivas.

### Infraestrutura de segurança como vantagem competitiva durável

**Caso emblemático**: grande banco varejista (US) sob consent order. Política prévia: "tudo dentro do firewall". Modern AI é cloud-based — política tornava cloud AI impossível.

Solução em 4 componentes:
1. **PII scrubbing on exit** — utterances de cliente perdem nomes, números de conta, valores antes de sair do firewall
2. **Synthetic data substitution** — valores fake substituem reais durante processamento externo
3. **Intent processing externally** — modelo cloud determina intenção e seleciona workflow
4. **Reassembly on return** — valores reais reinseridos internamente antes da resposta

Anos de investimento em segurança viraram **fundação para capabilities que competidores não conseguem replicar rapidamente**. Cada novo caso de uso reusa a infra: o tax é **front-loaded**.

### Quando o tax faz sentido vs é desperdício

- **Faz sentido**: quando habilita casos antes impossíveis (dados financeiros de cliente, registros de saúde, M&A confidencial)
- **É desperdício**: quando bloqueia trabalho sem habilitar solução para problemas reais. Quando processo formal é lento demais, **Shadow AI preenche o gap** — exatamente os riscos que o processo deveria prevenir

### Conexão com a Dimensão 1

Os 5 fundamentos do [[lucas-garcia-pit]] (API keys server-side, RLS, lógica server-side, rate limiting, webhooks assinados) são exatamente o tipo de infra que, **uma vez construída**, vira fundação reutilizável — assim como o pipeline de scrubbing do banco. **Mesmo princípio em escalas diferentes**: segurança bem-feita no dia 1 destrava casos de uso que nunca seriam possíveis depois.

---

## Dimensão 4: Auditoria de Segurança para Vibecoding

(Via [[artificial-intelligence-business]] / @thewizeai, [[2026-04-25_vibecoding-seguranca-auditoria-ia]])

### Tese

> "The dirty secret of vibecoding is that speed and security are inversely correlated."

Apps construídos rapidamente com LLMs não passam por nenhuma revisão de segurança. A maioria não tem auth checks, validação de entrada, nem ideia do que está exposto. Um único prompt pode replicar o processo de uma auditoria red team profissional ($15k+).

### O prompt de 6 blocos

| Bloco | Conteúdo |
|---|---|
| **Role + Scope** | "Act as senior security engineer. Assume hostile environment." Cobertura: frontend, backend, auth, DB, infra, third-party |
| **Core Objectives** | Vulnerabilidades em todos os severidade levels; falhas lógicas não-óbvias; construir threat model com perfis de atacantes |
| **Auth + Input** | Broken auth, privilege escalation, token leakage; SQL/NoSQL/template injection, XSS (stored/reflected/DOM), CSRF, file upload |
| **Data + API Logic** | Sensitive data exposure, hardcoded secrets, insecure storage; IDOR/BOLA, mass assignment, rate limiting, business logic abuse, race conditions |
| **Infra + Supply Chain** | CORS/CSP/HSTS misconfigured, debug endpoints expostos, env vars, cloud misconfig; pacotes vulneráveis, dependências maliciosas |
| **Ameaças Avançadas** | Logic flaws únicos ao sistema, feature abuse, cache poisoning, replay/timing attacks, **multi-step exploit chains** |

### O conceito de Attack Chain

O insight mais importante desta dimensão: **3 vulnerabilidades "low" podem se combinar em 1 "critical"**. Isso muda o modelo mental de segurança de checklist linear para grafo de dependências. O formato de output obriga o agente a mapear essas chains explicitamente.

### Relação com a Dimensão 1

Os 5 fundamentos da Dimensão 1 ([[lucas-garcia-pit]]) são **preventivos** (design-time). O prompt desta dimensão é **detective** (pré-deploy). Os dois são complementares: preventivo evita os erros mais comuns; detective pega o que passou.

---

---

## Dimensão 5: Remoção Ativa de Pegada Digital

(Via [[ai-technology]], [[2026-05-07_ai-technology-footprint-digital]])

### Tese

> "Deleting an app from your phone usually changes nothing online."

A internet acumula dados pessoais em camadas invisíveis: data brokers, resultados de busca, contas esquecidas, histórico de rastreamento e posts antigos. Ferramentas de IA e automação tornaram possível apagar anos de pegada digital em horas. A redução de 99,8% da exposição visível diminui rastreamento, golpes, spam e risco de roubo de identidade.

### O guia de 7 passos

| Passo | Ação | Ferramenta |
|-------|------|-----------|
| **1 — Data Brokers** | Opt-out manual em cada site de venda de dados | Spokeo, Whitepages, BeenVerified |
| **2 — Google Search** | Submeter "Google removal request" para remover páginas com dados pessoais | Formulário oficial Google |
| **3 — Contas esquecidas** | Gmail → pesquisar "Verify your email" → deletar cada conta encontrada | Gmail (busca de e-mails de verificação) |
| **4 — Vazamentos** | Verificar breaches → trocar todas as senhas expostas | **HaveIBeenPwned** |
| **5 — Rastreamento Google** | My Activity → Delete all → pausar Web & App Activity, Location History, YouTube History | Google My Activity / Activity Controls |
| **6 — Posts antigos** | Deletar/sobrescrever conteúdo em X, Reddit e Facebook | TweetDelete (X), Redact (Reddit), Activity Log (Facebook) |
| **7 — Prevenção futura** | E-mail alias por cadastro + navegador com bloqueio de tracker nativo | SimpleLogin (alias), Brave/Firefox (tracker blocker) |

### Distinção em relação à Dimensão 2

A Dimensão 2 é sobre **diagnóstico** (OSINT — descobrir o que está exposto). A Dimensão 5 é sobre **remoção** (apagar o que foi encontrado). São pares complementares:
- Diagnosticar primeiro (HIBP, ZoomEye, Namecheck) → depois remover (opt-out, formulário Google, delete de contas)
- **HaveIBeenPwned** aparece em ambas as dimensões — confirmação independente de sua centralidade como ponto de partida defensivo

---

---

## Dimensão 6: Checklist Jurídico-Técnico Pré-Lançamento

(Via [[today-in-ai]] / @PrajwalTomar_, [[2026-05-24_today-in-ai-checklist-prelancamento]])

### Tese

> "Vibe coders are getting sued."

Apps construídos rapidamente com LLMs enfrentam consequências jurídicas quando lançados sem as verificações de conformidade e segurança mínimas. Um desenvolvedor com 20+ anos e 60+ MVPs em contexto de agência documenta que os erros são **sistemáticos**, não acidentais — padrão recorrente em múltiplos clientes. "Builds that win demos, skipped checklists win incidents."

### O que é novo nesta dimensão

Esta dimensão é distinta das anteriores:
- **Dimensão 1** = como *construir* com segurança (design-time)
- **Dimensão 4** = como *auditar* o que foi construído (pré-deploy)
- **Dimensão 6** = o que verificar *na ordem certa* antes de abrir para usuários reais, com foco em **conformidade legal** e **sequência de prioridade**

O elemento inédito: **consequência jurídica** como motivador explícito — GDPR, CCPA e processos judiciais aparecem no wiki pela primeira vez como consequências reais de negligência em segurança.

### Os 6 pontos da checklist

| # | Item | Por quê é crítico |
|---|------|------------------|
| 1 | Política de privacidade + mapa de dados | "Legal exposure scales with user count" — GDPR/CCPA valem desde o primeiro dado coletado |
| 2 | RLS em cada tabela de usuário (Supabase) | Sem policies: "anyone can open DevTools and read the entire database" — não é exploit, é console aberto |
| 3 | Testes em caminhos de falha | Logins errados, resets para e-mails inexistentes; mensagens de erro não devem revelar existência de contas |
| 4 | Security headers aprovados | Revisão rápida do app como especialista de segurança — menos de 2 minutos, alto impacto |
| 5 | Revisão OWASP | Identifica SQL injection, XSS, controle de acesso quebrado e falhas de autenticação antes que usuários as descubram |
| 6 | Validação server-side em cada rota de escrita | "Zod on the client improves UX. It does not stop attackers." — atacantes desabilitam JS e usam Postman |

### A ordem de lançamento importa

O insight estrutural: não basta ter todos os itens — eles têm uma **sequência de prioridade** que maximiza a segurança por esforço. Seguir a ordem evita que o escalonamento de marketing amplifique um risco ainda não corrigido.

```
1. Privacidade (policy + data map)
2. RLS no Supabase
3. Auth em failure paths
4. Security headers
5. OWASP review
6. Server-side validation
→ SÓ ENTÃO: escalar marketing ou cobrar
```

"Each layer takes minutes to hours, not weeks."

### Novo ponto: failure-path testing (não coberto nas dimensões anteriores)

Dimensão 1 e Dimensão 4 não documentavam explicitamente o teste de *caminhos de erro*. Este é um requisito operacional novo:
- Testar o que acontece quando o usuário erra a senha
- Testar reset de senha para e-mail que não existe
- Verificar que rate limiting e bloqueios não revelam informação (ex: "conta não existe")

### Relação com as outras dimensões

- **Confirma Dimensão 1** (ponto #02 de [[lucas-garcia-pit]]: RLS no Supabase) com o ângulo consequência: "anyone can open DevTools"
- **Estende Dimensão 1** (ponto #03: lógica no servidor) com a distinção UX vs. segurança para o caso específico de Zod no cliente
- **Complementa Dimensão 4** (auditoria red team pré-deploy de [[artificial-intelligence-business]]): Dimensão 4 é *detective* (auditar o codebase inteiro como pentester), Dimensão 6 é *checklist ordenada* (6 itens obrigatórios antes do launch, independente da auditoria)

---

## Dimensão 7: Segurança no Front-End do SaaS

(Via [[gustavo-sextaro]], [[2026-06-08_gustavo-sextaro-seguranca-saas-frontend]])

### Tese

O front-end de um SaaS é uma superfície de ataque que desenvolvedores frequentemente ignoram ao construir rapidamente com LLMs. Tudo que está no bundle JavaScript é visível a qualquer usuário que abre o DevTools. O princípio é o mesmo da Dimensão 1 — "nunca confiar no cliente" — mas aplicado ao lado client-side, onde as armadilhas mais comuns ocorrem.

### Os 5 pontos de segurança front-end

Documentados em [[2026-06-08_gustavo-sextaro-seguranca-saas-frontend]]:

| Ponto | Prática | Por quê |
|-------|---------|---------|
| 01 | **Sem prefixo público em variáveis de ambiente** | `NEXT_PUBLIC_` e `VITE_` incluem a variável no bundle client-side — qualquer pessoa no DevTools vê a API key |
| 02 | **Proteger Source Maps em produção** | Source maps expõem o código TSX original no DevTools — atacante vê a estrutura exata do app |
| 03 | **LocalStorage não armazena tokens nem PII** | Acessível por qualquer JS na página (vetor de XSS); tokens de auth devem ir em cookies; dados pessoais (e-mail, CPF, telefone) não devem ir aqui |
| 04 | **Cookies com HTTP-only + Secure obrigatórios** | Flags que tornam o cookie inacessível ao JavaScript — única forma segura de persistir token de autenticação no cliente |
| 05 | **Session Storage limpo ao fechar aba + CORS/CSP configurados** | Session Storage deve limpar dados críticos ao fechar; CORS define origens autorizadas; CSP define de onde scripts podem ser carregados |

### Relação com a Dimensão 1

A Dimensão 1 ([[lucas-garcia-pit]]) e a Dimensão 7 ([[gustavo-sextaro]]) formam o par **back-end + front-end** da segurança de um SaaS:

| Aspecto | Dimensão 1 (Back-end) | Dimensão 7 (Front-end) |
|---------|----------------------|----------------------|
| Segredos | API keys no servidor | Nenhuma chave com prefixo público |
| Dados de usuário | RLS no Supabase + lógica server-side | Sem PII/tokens no LocalStorage ou Session Storage |
| Autenticação | Webhooks assinados | Cookies HTTP-only + Secure |
| Controle de acesso | Rate limiting nas APIs | CORS + CSP configurados |
| Princípio | Nunca confiar no cliente | O bundle client-side é público |

**Princípio comum**: ambas as dimensões seguem zero trust — **o cliente não é confiável**, seja via chamadas de API (Dim. 1) ou via acesso direto ao bundle/storage (Dim. 7).

---

## Síntese das sete dimensões

| Dimensão | Quem usa | Princípio | Quando aplicar |
|---|---|---|---|
| 1 — Desenvolvimento preventivo (back-end) | Dev individual com Claude Code | Zero trust; nunca confiar no cliente | Durante o design/build do servidor |
| 2 — Pessoal/OSINT (diagnóstico) | Usuário comum | Auditar a própria exposição | Periodicamente |
| 3 — Empresarial | Organização inteira | Segurança como infra reutilizável | Antes de habilitar IA enterprise |
| 4 — Vibecoding (pré-deploy) | Dev que vibecoda | Assume já comprometido; pense como atacante | Antes de cada deploy |
| 5 — Remoção ativa de pegada | Qualquer usuário | Diagnóstico sem remoção é ineficaz | Após diagnóstico (Dim. 2) e periodicamente |
| 6 — Pré-lançamento jurídico-técnico | Builder/founder antes do lançamento | Conformidade ativa; negligência tem consequência jurídica | Imediatamente antes de abrir para usuários reais |
| 7 — Segurança do front-end (client-side) | Dev construindo SaaS | O bundle client-side é público; nunca confiar no cliente | Durante o design/build do front-end |

**Padrão unificado**: a aceleração (LLMs no dev, internet nos dados, mandato corporativo) cria exposições invisíveis que só são corrigidas com **intenção ativa** — seja no design back-end ou front-end, na auditoria pessoal, na remoção ativa, na governança corporativa, no review pré-deploy ou na checklist jurídico-técnica pré-lançamento.

## Fontes

- [[2026-04-15_lucas-garcia-pit-seguranca-claudecode]] — 5 pontos de segurança back-end para apps com Claude Code
- [[2026-04-18_gustavo-melo-ferramentas-osint]] — 7 ferramentas OSINT para pesquisa e segurança digital
- [[2026-04-08_sidney-ferramentas-osint]] — 5 ferramentas OSINT usadas por profissionais (Sherlock, Maltego, SpiderFoot, Shodan, Google Dorking)
- [[2026-04-01_enterprise-ai-playbook-stanford]] — Shadow AI, segurança empresarial como enabler
- [[2026-04-25_vibecoding-seguranca-auditoria-ia]] — prompt red team completo para auditoria de apps vibecoded
- [[2026-04-30_gustavo-melo-investigacao-pessoas]] — 2 sites de investigação de pessoa física: Webmail e My7
- [[2026-05-07_ai-technology-footprint-digital]] — guia de 7 passos para remover 99,8% da pegada digital: data brokers, Google, contas esquecidas, HIBP, rastreamento, posts antigos e prevenção via SimpleLogin/Brave
- [[2026-05-24_today-in-ai-checklist-prelancamento]] — checklist jurídico-técnica pré-lançamento: GDPR/CCPA, RLS, failure-path testing, security headers, OWASP, validação server-side; 60+ MVPs de agência como fonte (@PrajwalTomar_)
- [[2026-06-08_gustavo-sextaro-seguranca-saas-frontend]] — 5 práticas de segurança front-end: env vars sem prefixo público, LocalStorage sem tokens/PII, cookies HTTP-only + Secure, Session Storage com limpeza automática, CORS/CSP configurados

> ⚠️ Nota de 2026-11-14: [[2026-11-12_ariacodez-osint-scammers-satira]] mostra retaliação ofensiva contra golpistas (rastreio de IP, acesso a dispositivos expostos). O wiki não endossa; o aproveitamento é defensivo (senhas padrão, isolar IoT, não clicar em links suspeitos).

> ⚠️ Nota de 2026-11-14: [[2026-11-14_antonio-louback-consulta-dados-pessoais]] promove um serviço de consulta de dados de terceiros (placa, localização, histórico de compras) como "segurança pessoal". O wiki não endossa nem registra o serviço; aproveitamento defensivo: reduzir a própria exposição (Dimensão 5) e desconfiar de promessas de "consultas grátis ilimitadas".

> ⚠️ Nota de 2026-12-17: [[2026-12-10_antonio-louback-site-geradores-dados-ficticios]] apresenta um site agregador com geradores de identidade e cartão fictícios, e-mail e telefone temporários e consultas de dados de pessoas. O wiki não registra o endereço. Aproveitamento defensivo: e-mail descartável ou alias em cadastros de baixo valor (Dimensão 5). Usar identidade ou cartão gerado para obter serviço é fraude, não privacidade.

> Nota de 2026-12-17: [[2026-12-11_max-ai-everyday-6-claude-skills-parecem-ilegais]] cita uma skill (Digital Footprint Eraser) que automatiza os pedidos de remoção em sites de busca de pessoas, reforçando a Dimensão 5. A mesma lista inclui uma skill de geolocalização de fotos (Geo Sleuth): uma foto externa publicada pode revelar a rua onde foi tirada.

> Nota de 2026-12-19: [[2026-12-13_kelviorocha-echo-dot-assist-claude]] propõe um LLM controlando a casa, inclusive a porta. Cuidados sugeridos pelo wiki (não pela fonte): deixar fechaduras e alarmes fora do que o assistente pode acionar ou exigir confirmação; revisar o código do firmware de terceiros antes de instalar; lembrar que os comandos podem ser enviados a serviços em nuvem.

> Nota de 2026-12-22: [[2026-12-13_eu-claude-codex-5-skills-gratuitas-github]] cita a [[cloudflare-security-audit]], skill que audita código de apps feitos com IA e reconfere cada achado. Promessa de "zero alarme falso" não verificada; use como segunda camada, não substituto de revisão humana.

## Lote de 2026-12-27

Riscos de instalar extensões de terceiros, autorizar conectores e dar o próprio login a plugins.

- [[2026-12-19_matheus-hunoff-100-coisas-instalar-claude]]
- [[2026-12-26_alexandre-broggio-mcp-whatsapp-meta]]
- [[2026-12-26_louis-lee-25-plugins-claude-code]]
