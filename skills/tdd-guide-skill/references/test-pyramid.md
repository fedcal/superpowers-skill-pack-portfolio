# Test pyramid (Mike Cohn) — distribuzione test per layer

> Modello mentale per **decidere dove scrivere test** quando hai una nuova
> feature: più test unit (fondo piramide), meno e2e (top piramide).

## La piramide

```
        ┌──────────────┐
        │      E2E     │  ~5-10% test totali, ~1+/critical-flow
        ├──────────────┤
        │ Integration  │  ~20-30%, copre interazione module/DB
        ├──────────────┤
        │     Unit     │  ~60-75%, copre logica isolata
        └──────────────┘
```

## Perché questa distribuzione?

| Layer | Velocità | Confidenza | Manutenzione |
|-------|----------|------------|--------------|
| Unit | ⚡ ms | 🟢 funzione corretta | 🟢 stabile |
| Integration | 🐢 s | 🟡 wiring corretto | 🟡 fixture |
| E2E | 🐌 min | 🔴 flow end-to-end | 🔴 flaky |

E2E sono **lenti, flaky, costosi da mantenere** ma danno la confidenza che il
sistema-vivente funziona. Unit sono **veloci, stabili, mirati** ma non
catturano problemi di integrazione.

## Anti-pattern: ice cream cone

```
        ┌──────────────┐
        │      E2E     │  ❌ molti
        ├──────────────┤
        │ Integration  │  qualcuno
        ├──────────────┤
        │     Unit     │  ❌ pochi
        └──────────────┘
```

Sintomi: build time > 30 min, test flaky, paura di refactor. Causa: skip
unit per "tanto l'e2e copre tutto" → impossibile bisecting.

## Quando ogni test?

### Unit (Java/JUnit, TS/Karma, Python/pytest)

- Domain logic (business rules) → 100% coverage target
- Pure function (input → output) → 100% coverage
- Utility / helper → 80%+ coverage

### Integration

- Repository ↔ DB (Testcontainers Spring, pytest-postgres)
- REST controller ↔ HTTP layer (@WebMvcTest, TestClient FastAPI)
- Frontend service ↔ HttpClient (HttpTestingController)

### E2E (Playwright, Cypress)

- Critical user flow (login → checkout → confirm)
- Cross-component interaction (form A → trigger event → component B updates)
- Browser-specific behavior (cookie, localStorage, SSR hydration)

Limita a **1 e2e per critical flow**, non testare tutto.

## Refs

- Cohn, *Succeeding with Agile* (2009) — capitolo Test Pyramid
- Martin Fowler, [TestPyramid](https://martinfowler.com/bliki/TestPyramid.html)
