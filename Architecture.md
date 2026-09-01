# Architecture

The principal architecture below is the Pokémon TCG Pocket production path.

```mermaid
flowchart LR
    A[Limitless Tournament API] --> B[Acquisition]
    B --> C[Evidence freeze]
    C --> D[Local reconstruction]
    D --> E[Core contracts]
    E --> F[MARS]
    F --> G[Reporting]
```

## Boundaries

1. **Acquisition** reads tournament discovery, details, standings, and pairings.
2. **Evidence freeze** records the exact tournament selection and immutable,
   hash-validated raw references.
3. **Local reconstruction** applies release eligibility, canonical deck identity,
   metagame aggregation, and matchup aggregation.
4. **Core contracts** express dense directional evidence for the shared analysis
   pipeline.
5. **MARS** applies uncertainty-aware analytical ranking.
6. **Reporting** writes ranking, heatmap, Excel report, manifest, and diagnostics.

The API provides atomic tournament evidence; it does not provide MARS or the
analytical aggregates consumed by MARS. Read [Limitless Tournament API](Limitless-Tournament-API),
[Reproducibility](Reproducibility), and [MARS Methodology](MARS-Methodology) for
the three principal boundaries.

## Game scope

### Pokémon TCG Pocket

The Tournament API is canonical/default. API failure does not silently fall
back to the old HTML path. Legacy HTML remains only for explicit rollback and
historical diagnostics.

### Physical Pokémon TCG

Physical TCG remains supported through its existing Limitless page-based
workflow. Tournament API acquisition has not yet been generalized to physical
TCG and remains post-v1 work.

Historical module names such as `scraper/` are compatibility surfaces; they do
not define the Pocket architecture.
