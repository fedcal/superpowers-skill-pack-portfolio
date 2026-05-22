# Six Thinking Hats (Edward De Bono)

> Framework per **multi-prospettiva strutturata** su un problema. Forza l'analisi
> da 6 angoli diversi prima di decidere. Riduce confirmation bias.

## I 6 cappelli

| Cappello | Prospettiva | Domande chiave |
|----------|-------------|----------------|
| 🤍 Bianco | Fatti / dati | Cosa sappiamo? Cosa manca? Quali metriche? |
| ❤️ Rosso | Emozioni / istinto | Come ci si sente? Gut feeling? Team morale? |
| 🖤 Nero | Critica / rischi | Cosa può andare male? Worst case? |
| 💛 Giallo | Ottimismo / valore | Beneficio? Why this could work? |
| 💚 Verde | Creatività | Alternative non ovvie? Lateral thinking? |
| 💙 Blu | Controllo / meta | Processo di scelta? Chi decide? Quando? |

## Applicazione al brainstorm tecnico

Sequenza raccomandata:

1. **Bianco** — raccogli fatti (current state, vincoli, metriche)
2. **Verde** — genera 5 alternative diverse (no judgment yet)
3. **Giallo** — per ogni alternativa, value proposition
4. **Nero** — per ogni alternativa, rischi/contro
5. **Rosso** — qual è il gut feeling del team?
6. **Blu** — sintesi + decisione + chi/quando

## Esempio: scegliere tra Postgres / Meilisearch / Algolia per search

- **Bianco**: dataset 700 articoli, growth rate 50/anno, p95 budget 200ms,
  budget infra €20/mese.
- **Verde**: Postgres `tsvector` / `pg_trgm` / Meilisearch self-hosted / Algolia
  hosted / embeddings RediSearch / Elasticsearch hosted.
- **Giallo per Postgres**: zero infra extra, già abbiamo expertise, costo €0.
- **Nero per Postgres**: scaling questionabile a 100k+ articoli, ranking
  primitivi.
- **Rosso**: team confortevole con SQL, eviterebbe servizio in più.
- **Blu**: decisione = Postgres con `pg_trgm` come MVP + plan-B Meilisearch
  se p95 > 500ms post-launch.

## Anti-pattern

- ❌ Saltare al Blu (decisione) senza Bianco/Verde/Giallo/Nero
- ❌ Saltare il Rosso (le emozioni del team contano per adoption)
- ❌ Usare ogni cappello in isolamento, non integrare

## Refs

- De Bono, *Six Thinking Hats* (1985)
- Wikipedia: <https://en.wikipedia.org/wiki/Six_Thinking_Hats>
