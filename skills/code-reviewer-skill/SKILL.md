---
name: code-reviewer-skill
description: Review pre-commit / pre-merge con checklist security + code smell + test coverage + immutability
category: review
triggers:
  - "review"
  - "PR"
  - "pull request"
  - "code review"
  - "verifica"
  - "controlla questo"
  - "before commit"
license: MIT
author: Federico Calò
---

# Code reviewer skill

> Auto-review post-code-generation o pre-merge. Checklist multi-aspetto:
> security, smell, coverage, immutability, naming.

## When to invoke

Auto-invoke quando:

- Hai appena scritto/modificato un blocco significativo di code
- L'utente chiede "review", "PR check", "verifica"
- Pre-commit (prima di proporre `git commit`)
- Pre-merge (prima di proporre `gh pr create`)

**Anti-trigger**: hot-fix urgente in produzione (skip review è scelta
consapevole, segnala "skipped review per emergenza"); doc-only change.

## Review checklist (per ogni file modificato)

### 1. Security ([security-checklist.md](references/security-checklist.md))

- [ ] Input validation a system boundary (REST, RPC, file upload)
- [ ] Output sanitization (HTML escape, JSON encode)
- [ ] Auth check su endpoint protetti
- [ ] No hardcoded secret (`grep -E "API_KEY|password|secret" --include="*.ts"`)
- [ ] SQL parametrized (no string concat)
- [ ] Error message non leak info sensibili (stack trace, paths interni)

### 2. Code smell ([code-smell-catalog.md](references/code-smell-catalog.md))

- [ ] Function < 50 righe
- [ ] File < 800 righe (split se sopra)
- [ ] Nesting < 4 livelli (estrai metodo se più profondo)
- [ ] Naming descriptive (no `tmp`, `data`, `helper`)
- [ ] No magic number (estrai costante con nome)
- [ ] No duplicated block (DRY)
- [ ] Cyclomatic complexity < 10 per metodo

### 3. Immutability

- [ ] Java: usa `record` per DTO, evita setter
- [ ] TS: spread / Object.freeze, evita mutazione array (.push) — preferisci concat
- [ ] Python: usa `@dataclass(frozen=True)` o Pydantic
- [ ] Funzioni pure dove possibile (no side effect su param)

### 4. Test coverage

- [ ] Test esistente per la nuova logica (no untested code path)
- [ ] Happy path + ≥1 error path
- [ ] Edge case (empty, max, null, unicode)
- [ ] Coverage non regredisce vs branch base

### 5. Error handling

- [ ] Errors handled explicitly (no silent swallow)
- [ ] User-friendly message per UI-facing
- [ ] Detailed log server-side (con request ID per correlation)
- [ ] No `catch(_)` vuoto

### 6. Performance

- [ ] No N+1 query (eager loading o batch)
- [ ] No leak (subscription unsubscribed, file handle closed)
- [ ] Caching opportunità identificate

## Review output format

Per ogni issue trovato, format strutturato:

```markdown
**[SEVERITY] [CATEGORY] [FILE:LINE]**

Issue: <descrizione>
Suggestion: <fix proposto>
Reference: <link a doc/best practice>
```

Severity: `CRITICAL` (block merge), `HIGH` (fix before merge), `MEDIUM` (fix
strongly recommended), `LOW` (nice-to-have).

## Anti-patterns review

- ❌ "LGTM" senza checklist → review inutile
- ❌ Bikeshedding (style minore) prima di security/correctness
- ❌ Review > 400 righe in 1 sessione (fatigue → miss issue)
- ❌ Review own code 5 min dopo aver scritto (no perspective)

## References

- [security-checklist.md](references/security-checklist.md) — OWASP-derived
  security checklist applicata
- [code-smell-catalog.md](references/code-smell-catalog.md) — catalogo smell
  con esempi Java/TS/Python

## Esempio invocazione

> **User**: "ho aggiunto il CommentController, controlla"
>
> **Claude (con code-reviewer-skill)**:
>
> Review CommentController.java:
>
> **[HIGH] [security] [CommentController.java:42]**
> Issue: nessuna validazione su `content` length (potenziale DoS via large payload)
> Suggestion: aggiungi `@Size(max = 10000)` su CommentRequest.content
> Reference: OWASP A03:2021 — Injection
>
> **[MEDIUM] [coverage] [CommentController.java:54]**
> Issue: nessun test per path `404 quando articleId non esiste`
> Suggestion: aggiungi `shouldReturn404WhenArticleNotFound()`
>
> ... etc
