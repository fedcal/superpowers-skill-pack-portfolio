---
name: brainstorming-skill
description: Genera 3-5 approcci diversi a un problema applicando metodi strutturati (Scientific Method, Six Thinking Hats) prima di sceglierne uno
category: thinking
triggers:
  - "brainstorm"
  - "what are the options"
  - "alternatives"
  - "approcci diversi"
  - "let's think about this"
  - "trade-off analysis"
license: MIT
author: Federico Calò
---

# Brainstorming skill

> Forza Claude a generare **3-5 approcci diversi** prima di proporne uno solo.
> Riduce il bias "primo approccio buono = approccio scelto" tipico dei LLM.

## When to invoke

Auto-invoke quando l'utente:

- Chiede esplicitamente brainstorm / alternatives / options
- Pone un problema **architetturale** (es. "come strutturo X", "che pattern uso")
- Pone un problema **di trade-off** (es. "performance vs leggibilità", "cloud vs self-hosted")
- Esita su una scelta tra ≥2 opzioni note

**Anti-trigger** (NON invocare): task lineare (es. "rinomina foo a bar"), bug
fix ovvio (stack trace + 1 root cause), domanda fattuale ("che versione di X").

## Steps

1. **Riconosci il problema** come "brainstorm-worthy" (multi-soluzione, no
   risposta unica).
2. **Enumera 3-5 approcci** distinti, con **diversificazione esplicita**:
   - Approccio A: implementazione "vanilla" (default reasonable)
   - Approccio B: ottimizzato per X (es. perf)
   - Approccio C: ottimizzato per Y (es. leggibilità, debug, costo)
   - Approccio D: contrarian / unconventional (forza il "left field")
3. **Per ciascun approccio**: 1 paragrafo (≤5 frasi) con pro / contro / fit per contesto.
4. **Comparison table** con 3-4 colonne (effort, risk, perf, fit-with-stack).
5. **Recommendation** finale con rationale + condizione di switch ("usa B
   se in futuro X").
6. **Ask user to choose** prima di implementare (no auto-pick salvo
   indicazione chiara).

## Anti-patterns

- ❌ Generare 5 varianti dello **stesso** approccio (e.g. tutti "use library X
  with config Y", "use library X with config Z"). Devono essere **distinti**.
- ❌ Proporre approccio "tecnicamente migliore" ignorando contesto stack/team
  (es. proporre Rust microservice in un monorepo TypeScript).
- ❌ Implementare immediatamente l'approccio "consigliato" senza chiedere
  conferma user (il valore della skill è la **scelta consapevole**).
- ❌ Brainstorming = dump di idee non strutturate. Sempre comparison table
  + recommendation + rationale.

## Decision framework

Quando applicare quale meta-metodo:

| Situazione | Metodo | Reference |
|------------|--------|-----------|
| Problema empirico (bug, performance) | Scientific Method | [scientific-method.md](references/scientific-method.md) |
| Problema multi-prospettiva (arch, business) | Six Thinking Hats | [six-thinking-hats.md](references/six-thinking-hats.md) |
| Problema di trade-off | ATAM-like utility tree | (futuro reference) |

## References

- [scientific-method.md](references/scientific-method.md) — metodo scientifico
  applicato al debug e all'analisi di problemi empirici
- [six-thinking-hats.md](references/six-thinking-hats.md) — De Bono framework
  per multi-prospettiva (facts, emotions, optimist, pessimist, creative, control)

## Esempio invocazione

> **User**: "devo aggiungere full-text search al portfolio. Che approcci ho?"
>
> **Claude (con brainstorming-skill)**: applica steps 1-6, propone:
> - A) Postgres `tsvector` + `pg_trgm` (vanilla, zero infra extra)
> - B) Meilisearch self-hosted (ottimizzato perf, +1 servizio)
> - C) Algolia hosted (ottimizzato DX, +costo €€)
> - D) Embeddings + RediSearch HNSW (semantic, riusa ml-service esistente)
>
> + comparison table effort/risk/perf/fit + recommendation con rationale.
