# Reproducibility

```text
LIVE → immutable raw evidence → exact refs/hashes → OFFLINE deterministic replay
```

Reproducibility is an explicit evidence contract:

- exact tournament IDs are frozen per run;
- the release-window scope is frozen per run;
- raw evidence is immutable and hash-validated under the current raw-store
  implementation;
- the manifest records exact raw references and hashes;
- OFFLINE replay requires zero network calls;
- hashes are validated before replay;
- replay deterministically rebuilds normalized and acquisition contracts;
- progress is reported during acquisition and replay.

HTTP response caching is not the source of truth. Frozen, validated evidence is.
See [Live Freshness](Live-Freshness) for the independent acquisition policy and
[Architecture](Architecture) for the downstream boundaries.

## Two different no-network workflows

**Exact Tournament API OFFLINE replay** starts from a frozen LIVE manifest and
its exact raw references. It validates hashes and reconstructs the canonical
Tournament API contracts deterministically.

**`--skip-scrape` compatibility rebuild** skips network acquisition and rebuilds
downstream core/MARS/report stages from already saved acquisition inputs. The
flag name is historical; it does not switch Pocket to legacy HTML and is not a
substitute for exact manifest-anchored replay.

Read [Outputs](Outputs) for the saved run manifest and persistence profiles.
