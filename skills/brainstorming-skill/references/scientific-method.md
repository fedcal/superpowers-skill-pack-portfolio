# Scientific method (applicato al brainstorm tecnico)

> Quando il problema è **empirico** (bug, performance regression, behavior
> imprevisto), applica scientific method per non saltare a conclusioni.

## I 5 step

1. **Observation** — quale comportamento osservato? Concreto, riproducibile.
2. **Hypothesis** — ipotesi causa-effetto **falsificabile** (no "qualcosa nel
   codice", sì "se elimino X il problema sparisce").
3. **Prediction** — se l'ipotesi è vera, cosa **dovresti** vedere?
4. **Experiment** — minimo intervento che valida/falsifica predizione.
   Single-variable change (no "cambio 3 cose e vediamo").
5. **Analysis** — confronto risultato vs predizione. Falsifica → nuova ipotesi.

## Applicazione al brainstorm

Per ogni approccio proposto, formula:

- **Hypothesis**: questo approccio risolve X perché Y.
- **Prediction**: post-implementazione misureremo Z (es. p95 < 200ms).
- **Experiment design**: come testare prima di committarsi al full build?
  (POC 30 min, benchmark, prototype throwaway)

Esempio: "se uso Postgres `pg_trgm` per full-text, l'ipotesi è che il dataset
≤100k articoli rientri sotto i 100ms p95. Prediction: index bitmap su 1k
articoli sample lo confermerà. Experiment: `EXPLAIN ANALYZE` su query sample
con dataset reale prima di dichiarare l'approccio vincente."

## Anti-pattern

- ❌ Hypothesis non falsificabile ("forse il DB è lento")
- ❌ Multi-variable experiment (cambio framework + cache + query insieme)
- ❌ Saltare experiment (commitarsi all'approccio "in teoria migliore")

## Refs

- Popper, *The Logic of Scientific Discovery* (1934)
- Feynman lectures on "what is science"
