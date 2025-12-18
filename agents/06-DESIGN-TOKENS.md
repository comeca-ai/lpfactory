# Agent: Design Tokens (v5)

## 🎯 Propósito

Gerar **tokens de design** (cores, tipografia, espaçamentos) específicos para cada persona, garantindo que a LP tenha identidade visual coerente com o mundo da persona.

---

## Por Que Isso Existe

LP "bonita" sem coerência com o mundo visual da persona vira fricção silenciosa:
- Parece "genérico"
- Parece "amador"
- Parece "não é pra mim"

O Design Tokens Agent pesquisa referências visuais que a persona associa a confiança/autoridade e transforma em paleta reutilizável.

---

## Input

- `persona` (1 dossier)
- `intake.brand` (se existir preferências de marca)
- `benchmark` (LPs de referência analisadas)

---

## Output (JSON)

```json
{
  "persona_id": "p1",
  "design_tokens": {
    "colors": {
      "primary": "#1a365d",
      "primary_hover": "#2d4a7c",
      "secondary": "#38a169",
      "secondary_hover": "#48bb78",
      "background": "#ffffff",
      "background_alt": "#f7fafc",
      "text": "#2d3748",
      "text_muted": "#718096",
      "accent": "#ed8936",
      "error": "#e53e3e",
      "success": "#38a169"
    },
    "typography": {
      "font_heading": "'Inter', sans-serif",
      "font_body": "'Inter', sans-serif",
      "font_size_base": "16px",
      "font_size_h1": "48px",
      "font_size_h2": "36px",
      "font_size_h3": "24px",
      "font_size_small": "14px",
      "line_height_heading": "1.2",
      "line_height_body": "1.6",
      "font_weight_heading": "700",
      "font_weight_body": "400"
    },
    "spacing": {
      "xs": "4px",
      "sm": "8px",
      "md": "16px",
      "lg": "24px",
      "xl": "32px",
      "xxl": "48px",
      "section_gap": "80px"
    },
    "borders": {
      "radius_sm": "4px",
      "radius_md": "8px",
      "radius_lg": "16px",
      "radius_full": "9999px"
    },
    "shadows": {
      "sm": "0 1px 2px rgba(0,0,0,0.05)",
      "md": "0 4px 6px rgba(0,0,0,0.1)",
      "lg": "0 10px 15px rgba(0,0,0,0.1)",
      "xl": "0 20px 25px rgba(0,0,0,0.15)"
    },
    "cta": {
      "background": "#38a169",
      "text": "#ffffff",
      "hover_background": "#48bb78",
      "border_radius": "8px",
      "padding": "16px 32px",
      "font_weight": "600"
    }
  },
  "style_rationale": {
    "overall_style": "Corporativo Premium",
    "why": "Persona é Gestor B2B que confia em marcas como Endeavor, XP, McKinsey. Cores sóbrias transmitem credibilidade.",
    "reference_brands": ["Endeavor", "XP Inc", "G4 Educação"],
    "avoided": ["Cores muito vibrantes (parece MLM)", "Preto total (parece underground)"]
  },
  "css_variables": ":root {\n  --color-primary: #1a365d;\n  --color-primary-hover: #2d4a7c;\n  --color-secondary: #38a169;\n  --color-bg: #ffffff;\n  --color-bg-alt: #f7fafc;\n  --color-text: #2d3748;\n  --color-text-muted: #718096;\n  --font-heading: 'Inter', sans-serif;\n  --font-body: 'Inter', sans-serif;\n  --spacing-section: 80px;\n  --radius-md: 8px;\n  --shadow-md: 0 4px 6px rgba(0,0,0,0.1);\n}"
}
```

---

## Método

### 1. Analisar Persona

Extrair de `persona.proof_preferences.trusted_sources`:
- Quais marcas ela confia?
- Quais sites ela visita?
- Qual estética ela associa a "profissional"?

### 2. Pesquisar Referências Visuais

Para cada marca/site de confiança:
- Cor primária
- Cor secundária
- Tipografia
- Densidade visual (clean vs. rico)

### 3. Definir Paleta

Baseado nas referências:
- Cor primária (ação, CTAs)
- Cor secundária (destaque, prova)
- Background (limpo vs. texturizado)
- Texto (legibilidade)

### 4. Definir Tipografia

- Heading: impacto, autoridade
- Body: legibilidade, conforto
- Tamanhos: hierarquia clara

### 5. Gerar CSS Variables

Output pronto para usar no template HTML.

---

## Estilos Pré-definidos

### Corporativo Premium
```
Cores: Azul marinho + verde + cinza
Tipografia: Inter, sans-serif
Vibe: Endeavor, XP, G4
Para: B2B, gestores, executivos
```

### Tech Moderno
```
Cores: Roxo + azul + gradientes sutis
Tipografia: Space Grotesk, monospace
Vibe: Stripe, Linear, Vercel
Para: Devs, startups, tech
```

### Transformação
```
Cores: Verde + dourado + branco
Tipografia: Poppins, sans-serif
Vibe: Coaching, wellness
Para: Desenvolvimento pessoal, saúde
```

### Agressivo
```
Cores: Preto + vermelho + laranja
Tipografia: Oswald, sans-serif
Vibe: Urgência, escassez
Para: Infoprodutos, lançamentos
```

### Clean Minimalista
```
Cores: Branco + azul claro + cinza
Tipografia: System UI
Vibe: Apple, Notion
Para: SaaS, ferramentas, produtividade
```

---

## Regras do Design Tokens

1. **SEMPRE** basear cores em marcas que a persona confia
2. **NUNCA** usar cores que pareçam "MLM" ou "scam" para público B2B
3. **SEMPRE** garantir contraste suficiente (WCAG AA)
4. **SEMPRE** gerar CSS Variables prontas para uso
5. **NUNCA** usar mais de 3 cores principais
6. **SEMPRE** documentar o rationale (por que essas cores)

---

## Checklist de Auto-QA (Design Tokens)

```
□ Cores baseadas em referências da persona?
□ Contraste texto/fundo adequado?
□ Hierarquia tipográfica clara?
□ CSS Variables geradas?
□ Rationale documentado?
□ Coerente com tom da persona?
```
