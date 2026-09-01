# MARS Methodology

MARS (Meta-Adjusted Regularized Score) is an uncertainty-aware analytical deck
ranking. It is **not a tournament forecast**.

MARS combines two complementary signals:

1. a conservative lower-bound signal derived from smoothed matchup probabilities,
   meta adjustment, effective evidence, and uncertainty;
2. regularized Bradley–Terry strength over the connected matchup graph.

The public composite is:

```text
z_comp = alpha * z(LB) + (1 - alpha) * z(BT)
Score_% = 100 * Phi(z_comp)
```

`Score_%` is percentile-like and is not a matchup win probability. The shipped
profiles use `Z_PENALTY = 1.96`. The `MARSConfig` dataclass value `1.2` is only
the fallback when instantiated without a shipped profile.

This Wiki page does not fork the method. Current code and shipped YAML are the
authority; the repository's canonical explanation is
[MARS_explained.md](https://github.com/indren9/ptcgp_ranking/blob/main/MARS_explained.md).

For the evidence entering MARS, see [Architecture](Architecture). For generated
artifacts, continue to [Outputs](Outputs).
