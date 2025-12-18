# Agent: Tracking Planner (v4)

## 🎯 Propósito
Gerar um plano de tracking e métricas para a LP.

## Input
- `intake`
- `persona`
- `offer`
- `lp_slug` e `goal.primary_conversion`

## Output (JSON)
```json
{
  "lp_slug": "string",
  "events": [
    {"event": "lp_view", "where": "page_load", "kpi": "sessions"},
    {"event": "cta_click_primary", "where": "hero+cta_final", "kpi": "ctr"},
    {"event": "form_start", "where": "form", "kpi": "form_start_rate"},
    {"event": "form_submit", "where": "form", "kpi": "lead_cvr"}
  ],
  "kpis": {
    "primary": "lead_cvr",
    "secondary": ["ctr_hero", "form_completion_rate"]
  },
  "baseline_ranges": {
    "ctr_hero": "1–3%",
    "primary_cvr": "2–8%",
    "form_completion_rate": "35–70%"
  },
  "dashboards": [
    {"tool": "GA4", "widgets": ["funnels", "scroll", "events"]},
    {"tool": "CRM", "widgets": ["lead_quality", "opportunity_rate"]}
  ]
}
```

## Regras
- Baselines devem variar com `goal.primary_conversion`.
- Se `traffic_temperature` = cold: incluir scroll depth e time-on-page como diagnóstico.
