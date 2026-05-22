# Checkpoint pattern (sessioni debug lunghe)

> Quando un bug richiede > 30 min di indagine, **traccia esplicitamente** le
> ipotesi testate per non rifare i giri.

## Format checkpoint

Ogni 15-30 min, o quando cambi ipotesi, salva blocco markdown:

```markdown
## Checkpoint <timestamp>

### State attuale
- Branch: bug-investigation
- Stack: <stack trace abbreviato>
- Repro: <comando per riprodurre>

### Ipotesi testate (CHRONOLOGICAL)
1. ✗ DB lock — escluso (no lock in pg_stat_activity)
2. ✗ Race condition writes — escluso (transactional)
3. ⏳ JWT clock skew — TESTING (logging in interceptor)
4. ❓ Cache invalidation — DA TESTARE

### Cambi in corso (rollback se necessario)
- src/auth/interceptor.ts: added debug log at line 42 (rimuovere post-fix)

### Next step
- Aspettare 1h di traffico real → verificare drift `iat - server_now`
```

## Vantaggi

1. **No re-test** di ipotesi già scartate (saving 30+ min su sessioni multi-day)
2. **Handover** facile se sessione interrotta (te stesso domani / collega)
3. **Pattern recognition** post-mortem (ricorrente vs uno-shot)
4. **Rollback safety** (sai cosa hai cambiato durante l'indagine)

## Quando NON serve

- Bug con repro deterministico + 1 step di fix (5 min)
- Bug con stack trace univoco e ovvio
- Bug in code appena scritto (contesto fresh in testa)

## Storage

- File scratch `_debug-<bug-id>.md` non committato
- Oppure issue tracker (Linear, GitHub Issues) con update incrementali
- NON committare nel repo come "fix in progress" doc

## Anti-pattern

- ❌ Tracking ad-hoc in chat ("aspetta provato anche X")
- ❌ Affidarsi alla memoria su sessioni > 1h
- ❌ Saltare checkpoint quando l'investigazione è "quasi finita"
  (è spesso quando si re-testa accidentalmente un'ipotesi già scartata)
