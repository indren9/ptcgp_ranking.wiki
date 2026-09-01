# PTCGP Ranking · MARS

PTCGP Ranking uses the **Limitless Tournament API as the canonical source for
Pokémon TCG Pocket**.

Limitless supplies atomic tournament evidence. PTCGP Ranking freezes that
evidence, reconstructs the analytical aggregates locally, and runs MARS.

```mermaid
flowchart LR
    A[Limitless Tournament API] --> B[Frozen tournament evidence]
    B --> C[Local meta + matchup reconstruction]
    C --> D[Dense directional contracts]
    D --> E[MARS]
    E --> F[Ranking / Heatmap / Report]
```

Physical Pokémon TCG remains supported through the existing Limitless
page-based workflow. Tournament API acquisition has not yet been generalized to
physical TCG; that is post-v1 work.

## Start here

- [Getting Started](Getting-Started)
- [Limitless Tournament API](Limitless-Tournament-API)
- [Architecture](Architecture)
- [Reproducibility](Reproducibility)
- [MARS Methodology](MARS-Methodology)
- [Outputs](Outputs)
- [Latest Completed Meta](Latest-Completed-Meta)
- [FAQ](FAQ)

Pocket LIVE acquisition produces frozen, hash-validated evidence that can be
replayed later with zero network access. See [Live Freshness](Live-Freshness)
for acquisition policy and [Reproducibility](Reproducibility) for the evidence
contract.

Tournament evidence/data comes from [Limitless TCG](https://limitlesstcg.com/).
Local aggregation, uncertainty handling, and MARS belong to PTCGP Ranking. This
independent project is not affiliated with or endorsed by Limitless TCG.
