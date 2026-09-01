# Limitless Tournament API Acquisition

For Pokémon TCG Pocket, the officially documented Limitless Tournament API is
the canonical/default acquisition interface. This describes an interface, not
endorsement of PTCGP Ranking. See the [Limitless developer documentation](https://docs.limitlesstcg.com/developer).

## What we read

- tournament discovery;
- tournament details;
- standings;
- pairings.

## What we do locally

- determine release-window eligibility;
- freeze the exact tournament selection;
- normalize deck identity;
- aggregate the metagame;
- aggregate directional matchups;
- generate dense directional contracts for the common core.

Canonical technical identity is `deck_id`. `deck_name` is display metadata and
does not replace that identity contract.

## What the API does not provide to MARS directly

The MARS ranking itself. The API supplies atomic tournament evidence; PTCGP
Ranking builds analytical aggregates and computes MARS locally.

Every Pocket LIVE run starts with fresh tournament discovery. Tournament payload
reuse depends on the separate stability policy described in [Live Freshness](Live-Freshness).
The resulting evidence contract and zero-network replay are documented in
[Reproducibility](Reproducibility).

Legacy HTML acquisition is not an equivalent Pocket source. It remains available
only for explicit rollback and historical diagnostics, with no silent fallback
from the API path.

Physical Pokémon TCG is supported through the existing page-based workflow;
Tournament API acquisition has not yet been generalized to it.
