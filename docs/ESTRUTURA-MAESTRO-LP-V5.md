# ESTRUTURA — MAESTRO LP FACTORY (v5)

> **Propósito:** construir uma máquina de Landing Pages de alta conversão baseada em **validação** + **persona** + **research/benchmark** + **Auto-QA** + **tracking** + **iteração rápida**.
>
> **Regra de ouro:** *não tente falar com todos os níveis de consciência na mesma página.*  
> Se você "vende para todos", você **não vende para ninguém**.

---

## O Que Mudou da V4 para V5

| Aspecto | V4 | V5 |
|---------|----|----|
| Validação de viabilidade | ❌ Não existe | ✅ Validator Agent (antes de tudo) |
| Auto-QA | Score 0-100 simples | ✅ Checklists específicos por output + loop de correção |
| Edição rápida | ❌ Refaz tudo | ✅ Editor Rápido (micro-edições em 2 min) |
| Versionamento | Nomenclatura sugerida | ✅ Comandos `/versions`, `/diff`, `/revert` |
| Objeções | Inferidas pelo LLM | ✅ Campos para fontes reais (URLs, citações) |
| Design/CSS | Template HTML sem estilo | ✅ CSS Variables por persona + sistema de estilos |

---

## 1) Definição do Sistema

### O que é (em 1 linha)
Um pipeline que recebe **um produto/oferta**, **valida viabilidade**, e devolve **LPs por persona** (copy + estrutura + CSS) prontas para publicar, com plano de mensuração, experimento e capacidade de iteração rápida.

### Entrada (intake)
- Produto / Oferta / Categoria
- Proposta de valor (rascunho)
- Provas disponíveis (cases, números, depoimentos, credenciais, demonstração)
- Restrições (claims proibidos, compliance, termos legais)
- Canais (ads / orgânico / email / parceria)
- Objetivo do funil (lead, call, trial, compra)
- Lista inicial de personas (se existir) + qualquer material bruto (entrevistas, áudios, notas)

### Saída (v5.0)
- ✅ **Validação de Viabilidade** (APROVADO / REJEITADO + pivôs sugeridos)
- ✅ **Persona Dossiers** (1 por persona) com campos obrigatórios + objeções com fontes
- ✅ **Offer Cards** (1 por persona) com promessa, mecanismo, stack, preço/CTA
- ✅ **Landing Pages** (1 por persona) em HTML + CSS Variables
- ✅ **Design Tokens** (cores, tipografia, espaçamentos por persona)
- ✅ **Planilha de Tracking** (eventos + KPIs + baseline)
- ✅ **Plano de Experimento** (hipótese + variações + sucesso)
- ✅ **Auto-QA Score** (>= 90) + lista de ajustes
- ✅ **Base estratégica** para Ads/Email/Conteúdo (derivada da LP)
- ✅ **Sistema de Versionamento** (v1.0, v1.1, v2.0...)

---

## 2) Princípios e Guardrails (não-negociáveis)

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

### 2.3 Prova vem antes de promessa "grande"
Se a promessa é forte, você precisa de **prova proporcional**.
Sem prova → reformular promessa para algo que você consegue sustentar.

### 2.4 Validação é obrigatória (NOVO V5)
Antes de gastar recursos em research/personas/LP, validar:
- Mercado existe?
- Público tem poder de compra?
- Problema é urgente?
- Existe prova de mercado?

### 2.5 Benchmark é obrigatório
Sem benchmark, você escreve "no escuro".
Benchmark não é copiar: é **entender padrões vencedores** + **evitar erros comuns**.

### 2.6 Auto-QA manda
Se a LP não passa no Auto-QA (>= 90), ela **não sobe**.
Se falhar, refazer **apenas a seção específica** (não tudo).

### 2.7 Iteração rápida (NOVO V5)
Nunca regenerar 100% quando pode editar 5%.
Comandos de micro-edição disponíveis para headlines, CTAs, objeções, urgência.

---

## 3) O que é importante saber sobre Personas

### 3.1 Campos obrigatórios do Persona Dossier

1) **Identidade e contexto**
- Nome curto da persona (rótulo)
- Função/cargo (B2B) ou perfil (B2C)
- Segmento, maturidade, tamanho (se aplicável)
- Ambiente de decisão (sozinho? com sócios? com time?)

2) **Nível de consciência**
- Em qual estágio ela está agora (dos 5)
- O que ela já tentou
- O que ela acredita que é a "causa" do problema

3) **F.U.I. — Dores Frequentes, Urgentes, Intensas**
- **Frequentes:** o que acontece todo dia
- **Urgentes:** o que precisa resolver logo
- **Intensas:** o que custa caro se ignorar (tempo, dinheiro, reputação)

4) **Desejo e transformação**
- Estado atual → estado desejado
- "Como ela mede sucesso" (KPIs, sensação, status, segurança)

5) **Objeções (5 principais) — COM FONTES (NOVO V5)**
- Objeção declarada ("não tenho tempo")
- Medo real por trás ("tenho medo de errar e perder dinheiro")
- Evidência exigida para destravar ("quero ver case parecido com o meu")
- **Fonte da objeção** (URL de review, comentário, fórum, entrevista)

6) **Gatilhos de compra (eventos)**
- O que faz a dor "virar urgência"?  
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

---

## 4) Área de Pesquisa e Benchmark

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

### 4.4 Regras de evidência (anti-hallucination)
- Se a LP citar números (stats, percentuais, ROI), o agente deve:
  - anexar **fonte** (URL)
  - ou transformar em claim qualitativo ("tende a", "na maioria dos casos", "é comum ver")
- Nada de "cases inventados".
- **Objeções devem ter fonte** (URL, citação de review, trecho de entrevista)

---

## 5) Arquitetura de Oferta por Persona (Offer Card)

Cada persona recebe um Offer Card. Campos:

- **Promessa (1 frase)**: resultado específico + contexto + prazo (se aplicável)
- **Mecanismo único**: "o que fazemos diferente"
- **Para quem é / não é**
- **Stack de valor** (3–7 bullets)
- **Como funciona** (3 passos)
- **Prova disponível** (links/ativos)
- **Preço / faixa / CTA** (ou "sob consulta")
- **Garantia / risco reverso** (se houver)
- **Objeções respondidas** (top 5) — com fontes

---

## 6) Template de Landing Page (estrutura vencedora)

### 6.1 Sequência recomendada (blocos)
1) **Hero**: headline + subheadline + CTA + 1 prova
2) **Identificação**: "se isso é você…"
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
- Sem superlativos vazios ("revolucionário") sem prova
- Um parágrafo = uma ideia
- "Você" > "nós"
- CTA sempre explícito (o que acontece depois do clique)

### 6.3 Design Tokens (NOVO V5)
Cada persona recebe um arquivo de design tokens:
- Cores primárias e secundárias
- Tipografia (heading, body)
- Espaçamentos
- Border radius
- Sombras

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

### 7.2 Checklists específicos (NOVO V5)

**RESEARCH:**
- □ Dados específicos (não genéricos)
- □ Fontes citadas
- □ Gap de mercado claro
- □ Linguagem real (citações)
- □ Dores profundas (não superficiais)
- □ Objeções reais com fonte

**PERSONAS:**
- □ 3 personas distintas
- □ Cada uma dor diferente
- □ Linguagem específica
- □ Jornada de compra
- □ "Como vender" acionável

**LP:**
- □ Headline específica (número/tempo/resultado)
- □ CTA above the fold
- □ Prova social
- □ Objeções endereçadas
- □ Urgência/escassez
- □ Garantia visível

### 7.3 Regra de correção
Se falhar em critérios críticos:
- Refazer **APENAS seção específica** (não tudo)
- Testar novamente
- Só passa se garantido

---

## 8) Tracking & Experimentos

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

### 9.1 Fluxo Principal — Geração e Versionamento

```
┌─────────────────────────────────────────────────────────────────────┐
│                         INPUT (INTAKE JSON)                         │
└─────────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│  AGENTE 0: VALIDATOR (NOVO V5)                                      │
│  • Mercado existe?                                                  │
│  • Público tem poder de compra?                                     │
│  • Problema é urgente?                                              │
│  • Prova de mercado existe?                                         │
│                                                                     │
│  ❌ REJEITADO → Sugerir pivôs ou parar                              │
│  ✅ APROVADO → Continuar                                            │
└─────────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│  AGENTE 1: ORCHESTRATOR                                             │
│  → Define quantas personas, quais agentes rodar, DoD                │
└─────────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│  AGENTE 2: PERSONA SYNTHESIZER                                      │
│  → Gera dossiers completos (F.U.I., objeções COM FONTES, linguagem) │
│  → AUTO-QA: São distintas? Acionáveis? Linguagem real?              │
└─────────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│  AGENTE 3: BENCHMARK RESEARCHER                                     │
│  → Coleta padrões de mercado, headlines, provas, VOC                │
│  → AUTO-QA: Dados reais? Gap claro? Fontes?                         │
└─────────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│  AGENTE 4: OFFER ARCHITECT                                          │
│  → Transforma persona em Offer Card (promessa, stack, mecanismo)    │
└─────────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│  AGENTE 5: DESIGN TOKENS (NOVO V5)                                  │
│  → Gera paleta de cores, tipografia, espaçamentos por persona       │
└─────────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│  AGENTE 6: LANDING PAGE WRITER                                      │
│  → Escreve LP completa (HTML + CSS) por persona                     │
└─────────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│  AGENTE 7: LANDING PAGE QA                                          │
│  → Audita com rubrica 0-100, corrige se < 90                        │
│  → Se falhar: refazer APENAS seção específica                       │
└─────────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│  AGENTE 8: TRACKING PLANNER                                         │
│  → Define eventos, KPIs, baselines                                  │
└─────────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│  AGENTE 9: EXPERIMENT DESIGNER                                      │
│  → Cria plano A/B (hipótese, variantes, stop rules)                 │
└─────────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│  AGENTE 10: PUBLISHER                                               │
│  → Prepara arquivos para versionamento                              │
│  → Salva como v1.0                                                  │
└─────────────────────────────────────────────────────────────────────┘
                                │
                                ▼
              ✅ LP v1.0 PRONTA + LOOP DE EDIÇÃO RÁPIDA
```

### 9.2 Fluxo de Edição Rápida (NOVO V5)

```
┌─────────────────────────────────────────────────────────────────────┐
│  AGENTE 11: EDITOR RÁPIDO                                           │
│  → Comandos de micro-edição sem regenerar tudo                      │
│                                                                     │
│  /refazer-headline [seção] [novo-foco]      → 2 min                 │
│  /trocar-estilo [de] [para]                 → 3 min                 │
│  /adicionar-objeção [qual] [resposta]       → 2 min                 │
│  /aumentar-urgencia [1-10]                  → 2 min                 │
│  /testar-variacao [elemento] [A] [B]        → 1 min                 │
│  /adaptar-para-persona [qual]               → 3 min                 │
│                                                                     │
│  → Versionamento automático (v1.1, v1.2...)                         │
└─────────────────────────────────────────────────────────────────────┘
```

### 9.3 Fluxo Pós-publicação (loop)
1) Ler métricas (GA4/Hotjar/CRM)
2) Detectar gargalo (CTR hero, form completion, etc.)
3) Sugerir 1 teste
4) Gerar nova variante via Editor Rápido
5) Versionar e publicar

---

## 10) Outputs e Padrão de Versionamento

Sugestão de nomenclatura:
- `output/{produto_slug}/validation/validation.v1.json`
- `output/{produto_slug}/personas/p1.json`
- `output/{produto_slug}/offers/p1.offer.json`
- `output/{produto_slug}/design-tokens/p1.tokens.json`
- `output/{produto_slug}/landing-pages/p1.v1.html`
- `output/{produto_slug}/landing-pages/p1.v1.css`
- `output/{produto_slug}/tracking/tracking-plan.v1.json`
- `output/{produto_slug}/experiments/ab-plan.v1.json`

**Comandos de versão (NOVO V5):**
```
/versions [produto]      → Lista todas versões
/diff v1.0 v2.0         → Mostra o que mudou
/revert v1.0            → Volta para versão anterior
/merge v1.1a v1.1b      → Compara variações lado a lado
```

---

## 11) Definição de Pronto (DoD)

- [ ] Validação passou (mercado viável)
- [ ] Existe 1 LP por persona
- [ ] Cada LP tem headline específica e CTA coerente
- [ ] Oferta está clara e "fechada"
- [ ] Existe prova suficiente (ou promessa foi ajustada)
- [ ] Objeções têm fontes documentadas
- [ ] Benchmark foi aplicado e documentado
- [ ] Design tokens gerados por persona
- [ ] Tracking plan foi gerado
- [ ] Auto-QA >= 90
- [ ] Tudo versionado com tags (`v1`, `v1.1`, etc.)

---

## 12) Comandos Principais V5

### Criar
```
/combo [termo]                    # Combo completo
/combo [termo] --dados-reais      # Com dados do usuário
/validar [termo]                  # Apenas validação
/estrategia [termo]               # Research + Personas
```

### Editar Rápido
```
/refazer-headline [seção] [novo-foco]
/trocar-estilo [de] [para]
/aumentar-urgencia [1-10]
/adaptar-para-persona [qual]
/testar-variacao [elemento] [A] [B]
/adicionar-elemento [tipo] [onde]
/remover-elemento [tipo] [qual]
/adicionar-objeção [qual] [resposta]
```

### Controlar Versões
```
/versions [produto]           # Listar versões
/diff v1.0 v2.0              # Comparar versões
/revert v1.0                 # Voltar para versão anterior
/merge v1.1a v1.1b           # Comparar variações lado a lado
```

### QA Manual
```
/qa research                 # Rodar QA no research
/qa personas                 # Rodar QA nas personas
/qa lp                       # Rodar QA na LP
```

---

## 13) Regras do Maestro V5

1. **SEMPRE** validar ANTES de qualquer outro agente rodar
2. **SEMPRE** rodar Auto-QA após outputs críticos
3. **NUNCA** passar material genérico
4. **NUNCA** regenerar tudo - oferecer edição rápida
5. **SEMPRE** manter histórico de versões
6. **SEMPRE** citar fontes para números e objeções
7. **SEMPRE** benchmark antes de criar LP
8. **SEMPRE** gerar design tokens por persona
9. **NUNCA** assumir - pesquisar ou perguntar
10. **SEMPRE** seguir checklists antes de entregar
