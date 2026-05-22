# Contributing to superpowers-skill-pack-portfolio

Grazie per voler contribuire! Questo pack raccoglie **skill obra-compliant**
prodotte durante uso reale di Claude Code + Superpowers su portfolio
brownfield.

## PR welcome

- **Nuove skill** per workflow ricorrenti (es. dependency-update, smoke-test,
  release-notes, perf-profile)
- **References aggiuntivi** per skill esistenti (paper, framework, cheat-sheet)
- **Refinement** trigger di auto-invocation (più semantici, meno keyword-based)
- **Correzioni** typo / link rotti / esempi obsoleti

## SKILL.md format obra-compliant

Ogni skill **deve** avere:

### Frontmatter YAML

```yaml
---
name: my-skill-name
description: Una frase che spiega cosa fa la skill
category: thinking | debugging | testing | review | maintenance | docs
triggers:
  - "trigger pattern 1"
  - "trigger pattern 2"
  - "trigger pattern N"
license: MIT
author: Federico Calò
---
```

### Body (≤500 parole, "always loaded")

Struttura raccomandata:

```markdown
# My skill name

> Una-frase tagline che riassume il valore della skill.

## When to invoke

- Trigger 1: situazione specifica
- Trigger 2: ...
- Anti-trigger: quando NON invocarla

## Steps

1. Step 1 (azione concreta)
2. Step 2
3. Step N

## Anti-patterns

- ❌ Cosa non fare
- ❌ Errori comuni da evitare

## References

- [theory.md](references/theory.md) — framework di base
- [example.md](references/example.md) — esempio reale
```

### references/ (lazy loaded)

File markdown che approfondiscono teoria, framework, cheat-sheet. Vengono
caricati **solo quando** Claude decide di averne bisogno (progressive
disclosure).

Naming: kebab-case, descriptive. Es. `scientific-method.md`, `six-thinking-hats.md`,
`red-green-refactor.md`.

## Progressive disclosure rules

✅ SKILL.md body ≤ 500 parole (essenziale per ogni invocazione)
✅ Dettagli teoria/esempi → references/ (caricati on-demand)
✅ Link a references/ esplicito nel body ("vedi
[scientific-method.md](references/scientific-method.md)")

❌ Body monolitico di 2000+ parole
❌ Tutto inline senza references/
❌ References/ senza link dal body (mai caricato)

## Frontmatter required keys

Lint CI verifica presenza di:

- `name` (kebab-case, unique nel pack)
- `description` (1 frase, < 200 char)
- `category` (uno tra: thinking, debugging, testing, review, maintenance, docs)
- `triggers` (array di pattern semantici, ≥ 3)
- `license` = MIT
- `author`

## references/ subdirs naming

Pattern: `references/<topic-kebab-case>.md`

Esempi accettati:
- `references/scientific-method.md`
- `references/checkpoint-pattern.md`
- `references/security-checklist.md`
- `references/code-smell-catalog.md`

Esempi rifiutati (PR feedback):
- `references/REF1.md` (non descriptive)
- `references/Scientific Method.md` (non kebab-case)
- `references/scientific_method.md` (snake_case invece di kebab-case)

## Workflow PR

1. Fork
2. Crea branch: `feat/skill-{nome}` o `fix/typo-{file}`
3. Aggiungi skill / refinement seguendo SKILL.md format
4. Esegui `npx markdownlint-cli2 skills/**/*.md` locale per validare
5. Apri PR con use case + esempio invocation real

## License contribution

Contribuendo accetti rilascio sotto **MIT** (stessa licenza repo).
