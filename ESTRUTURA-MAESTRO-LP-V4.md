# ESTRUTURA — MAESTRO LP FACTORY (v4)

> **Propósito:** construir uma máquina de Landing Pages de alta conversão baseada em **persona** + **escada de valor** + **research/benchmark** + **Auto-QA** + **tracking**.
>
> **Regra de ouro:** *não tente falar com todos os níveis de consciência na mesma página.*  
> Se você “vende para todos”, você **não vende para ninguém**.

---

## 1) Definição do sistema

### O que é (em 1 linha)
Um pipeline que recebe **um produto/oferta** e devolve **LPs por persona** (copy + estrutura) prontas para publicar, com plano de mensuração e experimento.

### Entrada (intake)
- Produto / Oferta / Categoria
- Proposta de valor (rascunho)
- Provas disponíveis (cases, números, depoimentos, credenciais, demonstração)
- Restrições (claims proibidos, compliance, termos legais)
- Canais (ads / orgânico / email / parceria)
- Objetivo do funil (lead, call, trial, compra)
- Lista inicial de personas (se existir) + qualquer material bruto (entrevistas, áudios, notas)

### Saída (v4.0)
- ✅ **Persona Dossiers** (1 por persona) com campos obrigatórios
- ✅ **Offer Cards** (1 por persona) com promessa, mecanismo, stack, preço/CTA
- ✅ **Landing Pages** (1 por persona) em HTML/MD + blocos reutilizáveis
- ✅ **Planilha de Tracking** (eventos + KPIs + baseline)
- ✅ **Plano de Experimento** (hipótese + variações + sucesso)
- ✅ **Auto-QA Score** (>= 90) + lista de ajustes
- ✅ **Base estratégica** para Ads/Email/Conteúdo (derivada da LP)

---

## 2) Princípios e guardrails (não-negociáveis)

### 2.1 Um-para-um
- **1 persona por landing page**
- **1 promessa principal por landing page**
- **1 CTA principal por landing page**

### 2.2 Um nível de consciência por vez
Cada LP escolhe *um* nível de consciência dominante:
- **Inconsciente** (não sabe que tem problema)  
- **Consciente do problema**
- **Consciente da solução**
- **Consciente do produto**
- **Mais consciente** (quase pronto)

> Misturar níveis = perda de clareza, queda de conversão e aumento de CAC.

### 2.3 Prova vem antes de promessa “grande”
Se a promessa é forte, você precisa de **prova proporcional**.
Sem prova → reformular promessa para algo que você consegue sustentar.

### 2.4 Benchmark é obrigatório
Sem benchmark, você escreve “no escuro”.
Benchmark não é copiar: é **entender padrões vencedores** + **evitar erros comuns**.

### 2.5 Auto-QA manda
Se a LP não passa no Auto-QA (>= 90), ela **não sobe**.

---

## 3) O que é importante saber sobre personas (para landing pages)

Aqui está o **mínimo obrigatório** que um estrategista (humano ou GPT) precisa saber.

### 3.1 Campos obrigatórios do Persona Dossier

1) **Identidade e contexto**
- Nome curto da persona (rótulo)
- Função/cargo (B2B) ou perfil (B2C)
- Segmento, maturidade, tamanho (se aplicável)
- Ambiente de decisão (sozinho? com sócios? com time?)

2) **Nível de consciência**
- Em qual estágio ela está agora (dos 5)
- O que ela já tentou
- O que ela acredita que é a “causa” do problema

3) **F.U.I. — Dores Frequentes, Urgentes, Intensas**
- **Frequentes:** o que acontece todo dia
- **Urgentes:** o que precisa resolver logo
- **Intensas:** o que custa caro se ignorar (tempo, dinheiro, reputação)

4) **Desejo e transformação**
- Estado atual → estado desejado
- “Como ela mede sucesso” (KPIs, sensação, status, segurança)

5) **Objeções (5 principais)**
- Objeção declarada (“não tenho tempo”)
- Medo real por trás (“tenho medo de errar e perder dinheiro”)
- Evidência exigida para destravar (“quero ver case parecido com o meu”)

6) **Gatilhos de compra (eventos)**
- O que faz a dor “virar urgência”?  
  Ex.: perdeu cliente, margem caiu, meta apertou, concorrente lançou, auditoria chegou…

7) **Linguagem e framing**
- Palavras/frases que ela usa
- Metáforas que funcionam
- Jargões que ela respeita (ou odeia)
- Tom: direto? analítico? inspirador? cético?

8) **Prova que ela aceita**
- Social proof (de quem?)
- Dados/estatísticas (de onde?)
- Demonstração (o que precisa ver?)
- Autoridade (quais credenciais importam?)

9) **Próximo passo aceitável**
- Qual CTA faz sentido para ela *agora*?  
  Ex.: baixar um guia, agendar call, entrar em trial, comprar.

> Observação: um bom editorial também precisa disso — porque a LP vira a “fonte” para Ads, email, posts, argumentos e provas.

---

## 4) Área de Pesquisa e Benchmark (direcionamentos + métricas)

> Sim: essa área precisa existir e ficar “hard-coded” no workflow.  
> Porque é aqui que você evita achismos.

### 4.1 O que pesquisar (checklist)
Para cada persona + oferta, coletar:

- 3 a 5 landing pages de referência (mesma categoria ou categoria adjacente)
- 1 a 3 páginas de pricing (se houver)
- 1 a 3 fontes de autoridade (relatórios, benchmarks, pesquisa de mercado)
- 5 a 10 frases reais do público (reviews, comentários, fóruns, entrevistas)

### 4.2 O que extrair do benchmark (padrões)
- Headline patterns (promessa, tempo, mecanismo, prova)
- Above-the-fold: CTA + prova + clareza
- Objeções tratadas e onde entram
- Formato de prova: cases, logos, números, before/after
- Oferta: como empacotam valor (stack)
- Risk reversal: garantias, trials, cancelamento
- Fricções: campos de formulário, excesso de scroll, jargão, falta de preço, etc.

### 4.3 Métricas e baseline (obrigatório)
Você precisa definir **baseline por etapa** (antes de rodar testes):

**Topo (lead magnet / ebook / diagnóstico leve)**
- CTR do CTA hero: 1–3%
- Conversão (lead): 2–8%
- Taxa de conclusão do formulário: 35–70%

**Meio (call / diagnóstico / demo)**
- CTR do CTA hero: 1–4%
- Conversão (agendamento): 0,5–3%
- Show rate (comparece): 50–80%

**Fundo (compra direta)**
- CTR do CTA hero: 1–5%
- Conversão (checkout): 0,5–5% (varia MUITO por ticket e tráfego)

> Essas faixas servem como “sinais”. O que manda é o histórico do seu negócio e do seu canal.

### 4.4 Regras de evidência (anti-hallucination)
- Se a LP citar números (stats, percentuais, ROI), o agente deve:
  - anexar **fonte** (URL)
  - ou transformar em claim qualitativo (“tende a”, “na maioria dos casos”, “é comum ver”)
- Nada de “cases inventados”.

---

## 5) Arquitetura de oferta por persona (Offer Card)

Cada persona recebe um Offer Card. Campos:

- **Promessa (1 frase)**: resultado específico + contexto + prazo (se aplicável)
- **Mecanismo único**: “o que fazemos diferente”
- **Para quem é / não é**
- **Stack de valor** (3–7 bullets)
- **Como funciona** (3 passos)
- **Prova disponível** (links/ativos)
- **Preço / faixa / CTA** (ou “sob consulta”)
- **Garantia / risco reverso** (se houver)
- **Objeções respondidas** (top 5)

---

## 6) Template de Landing Page (estrutura vencedora)

### 6.1 Sequência recomendada (blocos)
1) **Hero**: headline + subheadline + CTA + 1 prova
2) **Identificação**: “se isso é você…”
3) **Problema**: custo da inação (F.U.I.)
4) **Por que o jeito comum falha**
5) **Novo mecanismo** (seu método)
6) **O que você ganha** (benefícios + entregáveis)
7) **Provas** (cases, números, depoimentos, demo)
8) **Oferta e stack**
9) **Objeções e FAQ**
10) **Risk reversal** (se aplicável)
11) **CTA final**

### 6.2 Regras de copy (para conversão)
- Clareza > criatividade
- Sem superlativos vazios (“revolucionário”) sem prova
- Um parágrafo = uma ideia
- “Você” > “nós”
- CTA sempre explícito (o que acontece depois do clique)

---

## 7) Auto-QA (score + loop de correção)

### 7.1 Rubrica (0–100)
- Persona fit (0–20)
- Clareza above-the-fold (0–20)
- Oferta sem ambiguidade (0–15)
- Prova proporcional à promessa (0–15)
- Objeções tratadas (0–10)
- Fricção e UX textual (0–10)
- Consistência e tom (0–5)
- Tracking/CTA coerentes (0–5)

**Passa:** >= 90  
**Revisar:** 80–89 (obrigatório ajustar)  
**Reprova:** < 80 (refazer)

---

## 8) Tracking & Experimentos (para virar máquina)

### 8.1 Eventos mínimos (padrão)
- `lp_view`
- `cta_click_primary`
- `form_start`
- `form_submit`
- `checkout_start` (se houver)
- `purchase` (se houver)

### 8.2 O que testar primeiro
1) Headline (clareza e especificidade)
2) CTA (texto + promessa do próximo passo)
3) Prova no hero (logo / número / mini-case)
4) Oferta/stack (ordem e framing)
5) Fricção do formulário (campos)

### 8.3 Regra de teste
- 1 hipótese por teste
- 1 mudança dominante por variante
- sucesso definido por KPI primário + 1 secundário

---

## 9) Automação (n8n) — visão de fluxo

### 9.1 Fluxo A — Geração e versionamento
1) Trigger (Webhook/Form)
2) Orchestrator (decide quantas personas e quais ofertas)
3) Persona Synthesizer (gera dossiers)
4) Benchmark Agent (coleta padrões e frases)
5) Offer Architect (gera Offer Cards)
6) LP Writer (gera LPs)
7) QA Agent (score + correções)
8) Tracking Agent (plano de eventos)
9) Experiment Agent (AB plan)
10) Publisher Agent (salva em GitHub / pasta)

### 9.2 Fluxo B — Pós-publicação (loop)
1) Ler métricas (GA4/Hotjar/CRM)
2) Detectar gargalo (CTR hero, form completion, etc.)
3) Sugerir 1 teste
4) Gerar nova variante
5) Versionar e publicar

---

## 10) Outputs e padrão de versionamento

Sugestão de nomenclatura:
- `output/{produto_slug}/personas/p1.json`
- `output/{produto_slug}/offers/p1.offer.json`
- `output/{produto_slug}/landing-pages/p1.v1.html`
- `output/{produto_slug}/tracking/tracking-plan.v1.json`
- `output/{produto_slug}/experiments/ab-plan.v1.json`

---

## 11) Templates (copiar/colar)

### 11.1 Persona Dossier (JSON)
Ver `schemas/persona.schema.json` e `examples/persona.sample.json`.

### 11.2 Offer Card (JSON)
Ver `schemas/offer.schema.json`.

### 11.3 Landing Page Output (HTML/MD)
Ver `templates/landing-page.template.html`.

---

## 12) Definição de pronto (DoD)

- [ ] Existe 1 LP por persona
- [ ] Cada LP tem headline específica e CTA coerente
- [ ] Oferta está clara e “fechada”
- [ ] Existe prova suficiente (ou promessa foi ajustada)
- [ ] Benchmark foi aplicado e documentado
- [ ] Tracking plan foi gerado
- [ ] Auto-QA >= 90
- [ ] Tudo versionado com tags (`v1`, `v1.1`, etc.)

