# Getting Started

## Pokémon TCG Pocket

Pocket uses the Limitless Tournament API by default. A normal run performs
Tournament API acquisition, local meta and matchup reconstruction, MARS, and
reporting.

```bash
git clone https://github.com/indren9/ptcgp_ranking.git
cd ptcgp_ranking
python -m venv .venv
```

Activate the environment for your shell, then install and run:

```bash
python -m pip install -r requirements.txt
python -m cli.deck_ranking run --config config/pocket.yaml --progress
```

Outputs are routed below `outputs/` by game, format, and release. Continue with
[Outputs](Outputs), or read [Limitless Tournament API Acquisition](Limitless-Tournament-API)
to understand the input boundary.

`--skip-scrape` is a legacy flag name retained for compatibility. It requests a
no-network downstream rebuild from saved/frozen acquisition inputs; it does not
select legacy HTML. It is also distinct from exact Tournament API OFFLINE replay,
which starts from a frozen LIVE manifest and exact raw references. See
[Reproducibility](Reproducibility).

## Physical Pokémon TCG

Physical TCG is supported with:

```bash
python -m cli.deck_ranking run --config config/tcg.yaml --progress
```

Its current configuration uses the existing Limitless page-based acquisition
path. Tournament API acquisition has not yet been generalized to physical TCG.
The Pocket API-first architecture must not be inferred to cover every game.

For methodology, continue to [MARS Methodology](MARS-Methodology). For common
scope and source questions, see [FAQ](FAQ).
