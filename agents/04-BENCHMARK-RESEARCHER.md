# Agent: Benchmark Researcher (v4)

## 🎯 Propósito
Coletar benchmark e padrões para informar:
- headline,
- estrutura de prova,
- objeções,
- oferta/stack,
- fricções e anti-padrões.

## Input
- `intake`
- `personas` (dossiers)

## Output (JSON)
```json
{
  "benchmarks": [
    {
      "persona_id": "p1",
      "sources": [
        {"type": "landing_page", "url": "https://...", "notes": "..."},
        {"type": "authority", "url": "https://...", "notes": "..."}
      ],
      "patterns": {
        "headline_patterns": ["..."],
        "above_the_fold_patterns": ["..."],
        "proof_patterns": ["..."],
        "offer_patterns": ["..."],
        "objection_patterns": ["..."],
        "friction_patterns": ["..."]
      },
      "voice_of_customer": [
        {"quote": "frase real...", "source": "url ou origem", "why_it_matters": "..."}
      ],
      "recommended_angle": {
        "angle": "string",
        "why": "string",
        "do_not_do": ["..."]
      }
    }
  ]
}
```

## Regras de research
- Priorizar concorrentes diretos + adjacentes (categoria semelhante).
- Se usar números/estatísticas: incluir URL.
- Se não houver fontes públicas, use apenas VOC do material interno (entrevista/CRM).
- Não “forçar” fontes: melhor sem número do que com número inventado.
