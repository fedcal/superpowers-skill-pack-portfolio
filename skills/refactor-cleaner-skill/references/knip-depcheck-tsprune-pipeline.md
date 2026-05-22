# knip + depcheck + ts-prune pipeline (TypeScript/JavaScript)

> Pipeline completa per dead code detection JS/TS, con config esempi tested
> su monorepo Angular/Node.

## Tool overview

| Tool | Scope | Pro | Contro |
|------|-------|-----|--------|
| **knip** | Files, exports, deps, types, binaries | Più completo, monorepo-aware | Setup config iniziale può essere lungo |
| **depcheck** | npm deps only | Veloce, zero config | Solo deps, no exports/files |
| **ts-prune** | TS exports unused | Mirato | Non rileva file completi unused |

Raccomandato: **knip come primary tool** + depcheck/ts-prune come fallback /
cross-check.

## Setup knip (raccomandato)

```bash
npm install -D knip
```

`knip.json` (monorepo Angular):

```json
{
  "$schema": "https://unpkg.com/knip@5/schema.json",
  "workspaces": {
    ".": {
      "entry": ["src/main.ts", "src/main.server.ts", "server.ts"],
      "project": "src/**/*.{ts,tsx}",
      "ignore": [
        "src/environments/**",
        "src/**/*.d.ts"
      ],
      "ignoreDependencies": [
        "@angular/animations"
      ]
    }
  },
  "playwright": {
    "config": ["playwright.config.ts"],
    "entry": ["e2e/**/*.spec.ts"]
  }
}
```

Run:

```bash
npx knip                     # full report
npx knip --reporter compact  # 1-line per finding
npx knip --include files     # solo files unused
npx knip --include deps      # solo deps unused
npx knip --fix-type exports  # auto-fix removable exports (USA CON ATTENZIONE)
```

## Setup depcheck (fallback)

```bash
npx depcheck
```

`.depcheckrc`:

```json
{
  "ignores": ["@types/*", "eslint-*", "prettier"],
  "ignore-patterns": ["dist/", "coverage/"]
}
```

## Setup ts-prune (export-focused)

```bash
npx ts-prune --project tsconfig.json
```

Output:

```
src/utils/legacy.ts:42 - oldHelper (used in module)
src/services/auth.service.ts:108 - unusedExportedMethod
```

"used in module" = export usato internamente (safe da rendere non-export ma
non eliminabile).

## Workflow combinato

```bash
# 1. baseline test verde
npm test || exit 1

# 2. snapshot
git diff --stat HEAD > /tmp/baseline-diff.txt

# 3. run knip
npx knip --reporter compact > /tmp/knip-report.txt

# 4. cross-check con depcheck per deps
npx depcheck > /tmp/depcheck-report.txt

# 5. cross-check con ts-prune per exports
npx ts-prune > /tmp/tsprune-report.txt

# 6. triage manuale (no automation, decisioni umane)
cat /tmp/knip-report.txt | less

# 7. remove iterativo
git rm src/path/to/dead.ts
npm test || git checkout HEAD~1 -- src/path/to/dead.ts  # rollback se fail

# 8. commit atomico per ogni rimozione
git commit -m "refactor: remove unused module dead"

# 9. verifica bundle
npm run build
du -sh dist/
```

## False positive comuni

1. **Lazy route Angular**: knip non sempre rileva `loadComponent: () => import(...)`.
   → aggiungi in `entry` di knip.json
2. **DI tramite stringa**: `@Inject('TOKEN')` non rilevato da analyzer statico.
   → ignora manualmente
3. **CLI script**: file usato solo via `node script.mjs` non da import.
   → aggiungi a `entry`
4. **Test helper**: file usato solo da test, knip può segnalarlo.
   → aggiungi a `playwright.entry` o `vitest.entry`
5. **Plugin auto-load**: hooks/plugin caricati per filesystem scan.
   → ignora pattern

## Anti-patterns

- ❌ `knip --fix` su tutto (rimuove file false-positive)
- ❌ Ignorare knip.json setup (config tuning è il 50% del valore)
- ❌ Run senza test pre/post (no safety net)
- ❌ Batch removal (no bisect)

## Refs

- [knip docs](https://knip.dev/)
- [depcheck docs](https://github.com/depcheck/depcheck)
- [ts-prune docs](https://github.com/nadeesha/ts-prune) (deprecated, use knip)
