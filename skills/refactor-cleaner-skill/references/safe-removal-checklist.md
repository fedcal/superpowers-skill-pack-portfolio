# Safe removal checklist (multi-language)

> Prima di rimuovere code marcato come "dead" da knip/depcheck/vulture, segui
> questa checklist. **Mai rimuovere senza verifica**.

## Pre-removal checklist

- [ ] **Test suite verde** sul branch corrente
- [ ] **No work in progress** non committato (`git status` pulito)
- [ ] **Backup mentale**: hai un branch `master` o tag a cui tornare in caso?
- [ ] **Bisect-friendly**: rimuoverai 1 cosa per commit (non batch)

## Per ogni item del tool report

- [ ] **Cerca import dinamici** (`require()`, `import()`, `loadComponent`)
  che il static analyzer non vede
  ```bash
  grep -rE "require\(['\"].*${MODULE}|import\(['\"].*${MODULE}" .
  ```
- [ ] **Cerca string-based DI** (`@Inject('TOKEN_NAME')`, `getBean("name")`)
  ```bash
  grep -rE "['\"]${SYMBOL_NAME}['\"]" --include="*.ts" --include="*.java"
  ```
- [ ] **Cerca reflection** (`Class.forName`, `__import__`, `eval`)
- [ ] **Cerca plugin auto-loading** (filesystem scan, glob patterns)
- [ ] **Cerca CLI scripts** (`package.json` scripts, `setup.py` entry_points)
- [ ] **Cerca config-driven references** (YAML/JSON che linka classi)

## Removal step

1. `git checkout -b cleanup/<area>`
2. `git rm path/to/file.ts` (o cancella + `git add -u`)
3. `npm test && mvn test && pytest` → verde
4. `npm run build` → verde
5. `git commit -m "refactor: remove unused <name>"`
6. Repeat (1 item per commit)

## Post-removal verify

- [ ] **CI passa** su tutti i job (unit + integration + e2e + lint)
- [ ] **Bundle size** misurato pre/post
  ```bash
  npm run build && du -sh dist/  # confronta con baseline
  ```
- [ ] **Build time** misurato pre/post
- [ ] **Runtime smoke test** (deploy staging + check happy path)
- [ ] **Log analysis** post-deploy (rilevare 500 / NullPointerException / ImportError
  che indicano riferimento dinamico mancato)

## Rollback strategy

Se post-deploy emergono errori legati al rimosso:

1. `git revert <commit>` (revert atomico funziona perché commit erano isolati)
2. Re-deploy
3. Aggiungi a knip.json `ignore` per il falso positivo
4. Annota in changelog

## Anti-patterns

- ❌ Rimuovere senza grep per dynamic reference
- ❌ Batch removal "perché knip dice è inutile"
- ❌ Skip CI run perché "è solo cleanup"
- ❌ Force-push rewrite per "appiattire" la cleanup history (perdi bisect)
- ❌ Rimuovere file di test "non più necessari" senza verifica (potrebbe
  essere l'unico test su funzione critica)

## Refs

- [knip docs — safety](https://knip.dev/guides/handling-issues)
- Fowler, *Refactoring: Improving the Design of Existing Code* (2018)
