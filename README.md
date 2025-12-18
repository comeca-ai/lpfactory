# 🎼 MAESTRO LP FACTORY v5

> **Sistema completo para criar Landing Pages de alta conversão por persona, com validação automática, garantia de qualidade e iteração rápida.**

[![Version](https://img.shields.io/badge/version-5.0-blue.svg)]()
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

---

## O Que É

MAESTRO LP FACTORY v5 é um **pipeline de agentes** que transforma um produto/oferta em:

- ✅ **LPs específicas por persona** (não genéricas)
- ✅ **Validação de viabilidade** antes de gastar recursos
- ✅ **Auto-QA com score 0-100** e loop de correção
- ✅ **Design tokens por persona** (cores, tipografia)
- ✅ **Tracking plan e experimentos A/B** prontos
- ✅ **Edição rápida** sem regenerar tudo

**Em uma frase:** De um intake para LPs prontas em ~45 minutos com 95%+ de qualidade garantida.

---

## O Que Mudou da V4 para V5

| Aspecto | V4 | V5 |
|---------|----|----|
| Validação de viabilidade | ❌ | ✅ Validator Agent |
| Auto-QA | Score simples | ✅ Checklists específicos + loop |
| Edição rápida | ❌ Refaz tudo | ✅ Editor Rápido (2 min) |
| Versionamento | Nomenclatura | ✅ Comandos /diff /revert |
| Objeções | Inferidas | ✅ Com fontes documentadas |
| Design/CSS | HTML sem estilo | ✅ CSS Variables por persona |

---

## Pipeline de Agentes

```
INPUT (Intake JSON)
        │
        ▼
┌───────────────────────┐
│  01 VALIDATOR         │ ← NOVO: Valida viabilidade
│  Mercado existe?      │
│  Poder de compra?     │
└───────────────────────┘
        │
        ▼
┌───────────────────────┐
│  02 ORCHESTRATOR      │
│  Define personas      │
│  Define plano         │
└───────────────────────┘
        │
        ▼
┌───────────────────────┐
│  03 PERSONA           │
│  SYNTHESIZER          │ ← Objeções COM FONTES
│  + AUTO-QA            │
└───────────────────────┘
        │
        ▼
┌───────────────────────┐
│  04 BENCHMARK         │
│  RESEARCHER           │
│  + AUTO-QA            │
└───────────────────────┘
        │
        ▼
┌───────────────────────┐
│  05 OFFER ARCHITECT   │
└───────────────────────┘
        │
        ▼
┌───────────────────────┐
│  06 DESIGN TOKENS     │ ← NOVO: Cores/tipografia
└───────────────────────┘
        │
        ▼
┌───────────────────────┐
│  07 LP WRITER         │
└───────────────────────┘
        │
        ▼
┌───────────────────────┐
│  08 AUTO-QA           │ ← Loop de correção
│  Score >= 90?         │
└───────────────────────┘
        │
        ▼
┌───────────────────────┐
│  09-11 TRACKING +     │
│  EXPERIMENT +         │
│  PUBLISHER            │
└───────────────────────┘
        │
        ▼
┌───────────────────────┐
│  12 EDITOR RÁPIDO     │ ← NOVO: Micro-edições
│  /refazer-headline    │
│  /testar-variacao     │
└───────────────────────┘
        │
        ▼
    LP v1.0 PRONTA
```

---

## Quick Start

### 1. Clone o repositório

```bash
git clone https://github.com/seu-usuario/maestro-lp-factory-v5.git
cd maestro-lp-factory-v5
```

### 2. Configure o intake

Edite `examples/intake.sample.json` com seu produto.

### 3. Rode os agentes

**Opção A: Manual (ChatGPT/Claude)**
- Cole o conteúdo de cada agente em sequência
- Passe o output de um para o próximo

**Opção B: n8n (automatizado)**
- Importe `n8n/landing-page-maestro-v5.json`
- Configure credenciais (OpenAI/Anthropic)
- Rode o workflow

---

## Estrutura do Repositório

```
maestro-lp-factory-v5/
├── README.md
├── LICENSE
│
├── docs/
│   └── ESTRUTURA-MAESTRO-LP-V5.md    ← Documento principal
│
├── agents/
│   ├── 00-GLOBAL-RULES.md            ← Regras para todos
│   ├── 01-VALIDATOR.md               ← 🆕 Valida viabilidade
│   ├── 02-ORCHESTRATOR.md
│   ├── 03-PERSONA-SYNTHESIZER.md     ← Objeções com fontes
│   ├── 04-BENCHMARK-RESEARCHER.md
│   ├── 05-OFFER-ARCHITECT.md
│   ├── 06-DESIGN-TOKENS.md           ← 🆕 Cores/tipografia
│   ├── 07-LANDING-PAGE-WRITER.md
│   ├── 08-AUTO-QA.md                 ← 🆕 Checklists específicos
│   ├── 09-LANDING-PAGE-QA.md
│   ├── 10-TRACKING-PLANNER.md
│   ├── 11-EXPERIMENT-DESIGNER.md
│   ├── 12-EDITOR-RAPIDO.md           ← 🆕 Micro-edições
│   └── 13-PUBLISHER.md
│
├── schemas/
│   ├── intake.schema.json
│   ├── persona.schema.json
│   ├── offer.schema.json
│   ├── design-tokens.schema.json     ← 🆕
│   └── landing-page-output.schema.json
│
├── templates/
│   ├── landing-page.template.html
│   └── landing-page.template.css     ← 🆕
│
├── examples/
│   ├── intake.sample.json
│   └── persona.sample.json
│
└── n8n/
    └── landing-page-maestro-v5.json
```

---

## Comandos Principais

### Criar
```bash
/combo [termo]                    # Combo completo
/combo [termo] --dados-reais      # Com dados do usuário
/validar [termo]                  # Apenas validação
```

### Editar Rápido
```bash
/refazer-headline [seção] [novo-foco]
/trocar-estilo [de] [para]
/aumentar-urgencia [1-10]
/testar-variacao [elemento] [A] [B]
/adaptar-para-persona [qual]
/adicionar-objeção [qual] [resposta]
```

### Controlar Versões
```bash
/versions [produto]
/diff v1.0 v2.0
/revert v1.0
```

### QA Manual
```bash
/qa research
/qa personas
/qa lp
```

---

## Diferenciais V5

### 1. Validação Antes de Criar
Não gasta recursos em ideias não-viáveis. O Validator Agent verifica:
- Mercado existe? (volume de buscas)
- Público tem poder de compra?
- Problema é urgente?
- Existe prova de mercado?

### 2. Objeções com Fontes
Não inventa objeções. Documenta de onde veio:
- URL de review
- Trecho de entrevista
- Comentário de fórum
- Se inferido: marcado como "inference"

### 3. Design Tokens por Persona
Cores e tipografia baseadas em marcas que a persona confia:
- Gestor B2B → Endeavor, XP, G4 (cores corporativas)
- Dev → Stripe, Linear, Vercel (tech moderno)
- Coach → Verde, dourado, branco (transformação)

### 4. Edição Rápida
Não regenera tudo. Comandos de micro-edição:
- `/refazer-headline hero "novo foco"` → 2 min
- `/testar-variacao cta "A" "B"` → 1 min
- `/trocar-estilo de:premium para:agressivo` → 3 min

### 5. Versionamento Automático
Controle total de versões:
- v1.0 → v1.1 → v1.2 → v2.0
- `/diff` para ver mudanças
- `/revert` para voltar

---

## Métricas de Qualidade

| Métrica | Target |
|---------|--------|
| Auto-QA Score | >= 90 |
| Tempo para v1.0 | ~45 min |
| Tempo para edição | ~2 min |
| Objeções com fonte | 100% |
| Design tokens | 1 por persona |

---

## Licença

MIT License - veja [LICENSE](LICENSE).

---

## Créditos

- Baseado em Maestro LP Factory V4
- Incorpora conceitos do Maestro V3 (Validator, Auto-QA, Editor Rápido)
- Desenvolvido para o mercado brasileiro de infoprodutos e B2B

---

**Versão:** 5.0  
**Status:** ✅ Production Ready  
**Last Updated:** Dezembro 2024
