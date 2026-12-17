---
title: "Amazon KDP"
type: entity
category: platform
tags: [amazon, kdp, self-publishing, digital-products, distribuição]
source_count: 4
last_updated: 2026-12-17
---

# Amazon KDP (Kindle Direct Publishing)

Plataforma de auto-publicação da Amazon — sobe PDF do interior + PDF da capa + metadados, e a Amazon imprime sob demanda e cuida de logística. Royalties pagos no painel.

## Papel no wiki

Camada de distribuição para o arquétipo **low-content digital products** documentado por [[drew-huibregtse]] — livros de colorir, journals, planners. Difere do Amazon FBA ([[shimin-mohammadi]]) por **eliminar qualquer supply chain**: o operador só produz arquivos.

## Stack típico documentado

| Etapa | Ferramenta | Output |
|-------|------------|--------|
| Validação de nicho | [[helium-10]] + Claude | Veredito de viabilidade |
| Conteúdo | Claude | 40–60 páginas/prompts |
| Interior visual | Midjourney / Nanobanana / Higgsfield / Leonardo / ChatGPT | PDF interior |
| Listing | Claude | Title + bullets |
| Capa | Claude + Canva | PDF capa |
| Publicação | kdp.amazon.com | URL + royalties |

## Aparições no wiki

- [[2026-04-23_drew-huibregtse-sistema-amazon-kdp]] — sistema de 4 passos; geração de imagem via Gemini/Leonardo/Freepik; case $21.626/30 dias
- [[2026-05-09_drew-huibregtse-amazon-kdp]] — pipeline completo de 5 prompts Claude
- [[2026-05-14_drew-huibregtse-livros-colorir-ia]] — foco em livros de colorir; ChatGPT + Nano Banana no interior; dashboard real $13.392/mês (abr/2026); Tiny Gardens $22.062/30 dias
- [[2026-12-10_livros-de-colorir-kdp-chatgpt-capafy]] — ChatGPT escreve a história, ferramenta dedicada (Capafy / Color Koala) gera as páginas; expectativa rebaixada ("renda extra, não milionário"); royalty "até 60%" antes do custo de impressão

## Relacionado

- [[drew-huibregtse]] — criador do método documentado
- [[helium-10]] — validação de nicho complementar
- [[shimin-mohammadi]] — par sobre Amazon FBA (físico) — contraponto estrutural
- [[claude-code]] — LLM-base do pipeline
