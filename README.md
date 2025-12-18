# Maestro LP Factory v4

Um blueprint (e um kit de prompts) para **automatizar** a criação de **Landing Pages de alta conversão** por **persona**, com:
- pesquisa e benchmark guiados,
- arquitetura de oferta por nível de consciência,
- geração de LP (copy + estrutura),
- Auto-QA com score e loop de correção,
- plano de tracking + plano de experimento,
- saída pronta para versionamento (GitHub).

> Objetivo: transformar “eu tenho um produto” em **LPs específicas** (1 por persona) + **ofertas claras** (1 por persona) + **base estratégica** para Ads/Email/Conteúdo.

---

## Por que isso existe?

Landing page “genérica” vira um saco sem fundo de retrabalho.
Quando você **separa por persona**, você ganha:
- mensagem com **precisão**,
- oferta com **clareza**,
- prova com **relevância**,
- CTA com **coerência** (com o nível de consciência).

Regra de ouro: **1 landing page = 1 persona = 1 promessa principal**.

---

## O que você precisa para rodar

- n8n (self-hosted ou cloud)
- credenciais de LLM (OpenAI / Anthropic / outro)
- credenciais de scraping/research (ex.: Firecrawl)
- GitHub token (para criar PR/commits) — opcional
- (recomendado) uma planilha (Sheets/Airtable) como “estado do funil/produção”

---

## Estrutura do repositório

- `docs/ESTRUTURA-MAESTRO-LP-V4.md` → documento principal (regras, métricas, templates)
- `agents/` → prompts dos agentes (copie/cole no n8n ou use em GPTs)
- `schemas/` → contratos de entrada/saída (JSON Schema)
- `templates/` → templates de LP (HTML/MD) com placeholders
- `n8n/` → workflow(s) de automação (skeleton)
- `examples/` → exemplos de input e output

---

## Quickstart (mínimo viável)

1. Leia o documento principal: `docs/ESTRUTURA-MAESTRO-LP-V4.md`
2. Preencha um `examples/intake.sample.json` com:
   - produto/oferta
   - público alvo
   - constraints (provas que existem, claims permitidos, etc.)
3. Rode manualmente os agentes na ordem:
   1) Persona Synthesizer → 2) Benchmark → 3) Offer Architect → 4) LP Writer → 5) QA → 6) Tracking → 7) Experiment
4. Versione os outputs (`/output/...`) no GitHub.

Quando quiser automatizar, importe `n8n/landing-page-maestro-v4.json` e conecte credenciais.

---

## Licença

MIT (veja `LICENSE`).
