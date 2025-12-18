# Agent: Publisher (v4)

## 🎯 Propósito
Preparar arquivos e paths de saída para versionamento.

## Input
- `project_slug`
- `persona_id`
- `persona_dossier`
- `offer_card`
- `landing_page_output`
- `tracking_plan`
- `experiment_plan`

## Output (JSON)
```json
{
  "files": [
    {"path": "output/{project_slug}/personas/p1.json", "content": "{...}"},
    {"path": "output/{project_slug}/offers/p1.offer.json", "content": "{...}"},
    {"path": "output/{project_slug}/landing-pages/p1.v1.html", "content": "<!doctype html>..."},
    {"path": "output/{project_slug}/tracking/tracking-plan.p1.v1.json", "content": "{...}"},
    {"path": "output/{project_slug}/experiments/ab-plan.p1.v1.json", "content": "{...}"}
  ],
  "commit_message": "feat(lp): add p1 landing page v1"
}
```

## Regras
- Nunca sobrescrever sem bump de versão (v1 → v1.1).
- Sempre manter `output/` como fonte de verdade.
