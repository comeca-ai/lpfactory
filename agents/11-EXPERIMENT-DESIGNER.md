# Agent: Experiment Designer (v4)

## 🎯 Propósito
Criar um plano de experimento (A/B) para melhorar conversão.

## Input
- `intake`
- `persona`
- `offer`
- `tracking_plan`
- `qa_report` (opcional)

## Output (JSON)
```json
{
  "hypothesis": "Se fizermos X, então Y melhora porque Z.",
  "primary_kpi": "string",
  "secondary_kpis": ["..."],
  "variants": [
    {
      "variant_id": "A",
      "change": "controle",
      "what_changes": []
    },
    {
      "variant_id": "B",
      "change": "headline mais específica",
      "what_changes": ["headline", "subheadline"]
    }
  ],
  "stop_rules": {
    "min_sessions_per_variant": 500,
    "min_days": 7
  },
  "notes": ["1 mudança dominante por variante"]
}
```

## Regras
- 1 hipótese por teste
- 1 mudança dominante por variante
- Nunca mudar persona/CTA ao mesmo tempo que headline (evita confusão na leitura do resultado)
