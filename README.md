# superpowers-skill-pack-portfolio

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Markdown lint](https://github.com/fedcal/superpowers-skill-pack-portfolio/actions/workflows/lint.yml/badge.svg)](https://github.com/fedcal/superpowers-skill-pack-portfolio/actions/workflows/lint.yml)

> **5+ Superpowers skills** (formato obra-compliant) prodotti durante 15+
> iterazioni di skill design su un portfolio brownfield in produzione (Angular
> 21 SSR + Spring Boot 3.4 + FastAPI + Telegram-bot).

---

## What is Superpowers?

[Superpowers](https://github.com/obra/superpowers) (`obra/superpowers`) è un
sistema di **skill** per Claude Code: pacchetti riutilizzabili che Claude
auto-invoca quando il task lo richiede. Ogni skill è un file `SKILL.md` con:

- **Frontmatter YAML** (name, description, category, triggers)
- **Body essenziale** (≤500 parole, "always loaded")
- **references/** sub-directory (caricati on-demand via progressive disclosure)

Skill ben progettata = Claude più "esperto" senza inflare il prompt principale.

Questo repository **non è affiliato** a `obra/superpowers` upstream. È una
**collezione di skill prodotte durante l'uso reale** del framework su un
portfolio professionale in produzione (https://federicocalo.dev).

---

## Why this pack?

Le skill upstream coprono pattern generali; quelle qui dentro nascono da
**workflow ricorrenti** che ho consolidato dopo 6+ mesi di pair-programming
quotidiano con Claude Code:

- "Devo brainstormare 3 approcci a un problema": brainstorming-skill
- "Bug riproducibile ma misterioso": debugging-skill (scientific method)
- "Nuova feature → scrivi tests first": tdd-guide-skill
- "PR review pre-merge": code-reviewer-skill
- "Dead code cleanup post-refactor": refactor-cleaner-skill

Ogni skill ha **progressive disclosure** rigorosa: SKILL.md body ≤500 parole +
references/ caricati solo quando servono. Niente token waste.

---

## 5 Skills (go-live)

| # | Skill | Categoria | Quando si auto-invoca |
|---|-------|-----------|------------------------|
| 1 | [brainstorming-skill](skills/brainstorming-skill/SKILL.md) | thinking | "brainstorm", "what are the options", "alternatives" |
| 2 | [debugging-skill](skills/debugging-skill/SKILL.md) | debugging | bug report, crash, unexpected behavior |
| 3 | [tdd-guide-skill](skills/tdd-guide-skill/SKILL.md) | testing | "new feature", "bug fix", "implement" |
| 4 | [code-reviewer-skill](skills/code-reviewer-skill/SKILL.md) | review | post-write check, PR review |
| 5 | [refactor-cleaner-skill](skills/refactor-cleaner-skill/SKILL.md) | maintenance | dead code, unused imports, dependency analysis |

### Espansione futura (Y2)

- doc-updater-skill (auto-sync docs post-feature)
- build-error-resolver-skill (auto-fix build failures)

Community contributions welcome — vedi [CONTRIBUTING.md](CONTRIBUTING.md).

---

## How to install

### Option 1 — clone in ~/.claude/skills/

```bash
git clone https://github.com/fedcal/superpowers-skill-pack-portfolio.git \
   ~/.claude/skills/portfolio-pack
```

Claude Code rileva automaticamente le skill in `~/.claude/skills/**/SKILL.md`.

### Option 2 — selettivo

```bash
mkdir -p ~/.claude/skills/brainstorming
cp -r skills/brainstorming-skill/* ~/.claude/skills/brainstorming/
```

### Option 3 — skill marketplace (futuro)

Quando il marketplace ufficiale supporterà pack 3rd-party, sarà installabile via:

```bash
# placeholder, marketplace API TBD
claude skill install fedcal/superpowers-skill-pack-portfolio
```

---

## Repository structure

```
superpowers-skill-pack-portfolio/
├── README.md
├── LICENSE                                       # MIT
├── CONTRIBUTING.md
├── .github/workflows/lint.yml
└── skills/
    ├── brainstorming-skill/
    │   ├── SKILL.md
    │   └── references/
    │       ├── scientific-method.md
    │       └── six-thinking-hats.md
    ├── debugging-skill/
    │   ├── SKILL.md
    │   └── references/
    │       ├── checkpoint-pattern.md
    │       └── scientific-method.md
    ├── tdd-guide-skill/
    │   ├── SKILL.md
    │   └── references/
    │       └── red-green-refactor.md
    ├── code-reviewer-skill/
    │   ├── SKILL.md
    │   └── references/
    │       ├── security-checklist.md
    │       └── code-smell-catalog.md
    └── refactor-cleaner-skill/
        ├── SKILL.md
        └── references/
            └── knip-depcheck-tsprune-pipeline.md
```

---

## Skill design principles

Tutte le skill di questo pack rispettano:

1. **Progressive disclosure** — SKILL.md body essenziale ≤500 parole, dettagli in references/
2. **Frontmatter completa** — name, description, category, triggers (pattern di invocazione)
3. **When to invoke** — bullet list di trigger semantici
4. **Steps** — workflow numerato (1, 2, 3) per esecuzione
5. **Anti-patterns** — cose da NON fare (esplicito)
6. **References** — link a teoria / framework / paper (non re-inventare ruota)

---

## Contributing

PR welcome — vedi [CONTRIBUTING.md](CONTRIBUTING.md) per:

- SKILL.md format obra-compliant
- Progressive disclosure rules (max 500 parole body)
- Frontmatter required keys
- references/ subdirs naming

---

## Disclaimer

- **Non affiliato** a `obra/superpowers`. Pack indipendente di skill custom.
- **MIT license** — usa, modifica, redistribuisci liberamente.
- Skill testate su stack specifico (Java/TS/Python). Adatta al tuo contesto.

---

## Articoli cornerstone

Workflow completo descritto in:

- [Claude Code workflow: cornerstone](https://federicocalo.dev/career/claude-code-workflow/)
- [Superpowers framework](https://federicocalo.dev/career/superpowers/)
- [GSD framework](https://federicocalo.dev/career/gsd/)

---

## License

MIT © 2026 Federico Calò — see [LICENSE](LICENSE).
