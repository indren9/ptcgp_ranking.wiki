# Outputs

A completed run can expose these user-facing artifacts:

- **ranking** — MARS scores and supporting analytical columns;
- **heatmap** — observed directional win rates for the selected decks;
- **Excel report** — styled matchup and ranking views;
- **run manifest** — scope, provenance, parameters, references, and hashes;
- **coverage and diagnostics** — evidence completeness and investigation data
  where relevant.

## Saving profiles

| Profile | Purpose |
| --- | --- |
| `user` | Compact final ranking, heatmap, report, relevant wildcard output, and manifest |
| `reproducible` | User artifacts plus saved acquisition contracts for no-network rebuilds |
| `debug` | Rich intermediate matrices, diagnostics, and timestamped artifacts |

The exact persistence rules and filenames are maintained in the repository's
[saved output contract](https://github.com/indren9/ptcgp_ranking/blob/main/docs/output_contract.md).
That document is authoritative; this page describes the public surface without
duplicating the complete internal inventory.

The manifest is central to exact Tournament API replay. Read
[Reproducibility](Reproducibility). For a published example, see
[Latest Completed Meta](Latest-Completed-Meta).
