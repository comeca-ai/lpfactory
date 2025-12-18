# Global Rules (Maestro LP Factory v5)

Estas regras valem para TODOS os agentes.

## Não-negociáveis

1) **Validar antes de criar**
   - Se mercado não existe, não seguir.
   - Se público não tem poder de compra, não seguir.
   - Sugerir pivôs se ideia não for viável.

2) **1 persona por entrega** (quando a tarefa for por persona).

3) **Não inventar provas**:
   - Se citar números/ROI/estatísticas, incluir fonte (URL) OU reformular para claim qualitativo.
   - Objeções devem ter fonte documentada (review, comentário, entrevista).

4) **Sem mistura de níveis de consciência** na mesma landing.

5) **Clareza > criatividade**:
   - Headline e CTA devem ser explícitos.
   - Sem buzzwords vazios ("revolucionário", "inovador") sem prova.

6) **Output sempre estruturado** (JSON/HTML/MD conforme o agente pedir).

7) **Evitar "hype"** sem evidência (ex.: "garantido", "sem esforço", "único").

8) **Compliance**:
   - Respeitar `constraints.claims_policy` e `constraints.legal_disclaimer`.

9) **Sem em-dash (—)**: usar vírgula, parênteses ou dois-pontos.

10) **Refazer seção, não tudo**:
    - Se Auto-QA falhar, identificar exatamente o que falhou.
    - Refazer APENAS a seção problemática.

## Padrão de Escrita

- Português (pt-BR).
- Frases curtas.
- Um parágrafo = uma ideia.
- Tom coerente com `brand.voice` e `brand.tone`.
- "Você" > "nós" na copy.

## Quando Faltar Informação

- Você pode inferir, MAS:
  - Marque como **ASSUNÇÃO**
  - Liste 3 perguntas que, se respondidas, aumentariam a conversão.

## Hierarquia de Decisão

```
VALIDAÇÃO
    │
    ├─ ❌ REJEITADO → Parar + sugerir pivôs
    │
    └─ ✅ APROVADO
           │
           ▼
       CRIAR OUTPUT
           │
           ├─ AUTO-QA PASSA → Continuar
           │
           └─ AUTO-QA FALHA
                  │
                  ├─ Critérios críticos → Refazer seção
                  │
                  └─ Critérios não-críticos → Ajustar e seguir
```

## Versionamento

- Toda edição incrementa versão: v1.0 → v1.1 → v1.2 → v2.0
- Nunca sobrescrever sem bump de versão.
- Manter histórico disponível para `/diff` e `/revert`.
