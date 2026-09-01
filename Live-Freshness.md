# Live Freshness

Pocket LIVE acquisition separates tournament discovery, tournament-payload
freshness, immutable raw reuse, and HTTP response caching.

## Policy

| State | Behavior |
| --- | --- |
| `/tournaments` discovery | Always fresh |
| `NEW` | Fresh details, standings, and pairings |
| `RECENT <72h` | Fresh details, standings, and pairings |
| `STABLE >=72h` with validated immutable raw | Raw reuse permitted |

Missing or unparseable discovery dates receive conservative fresh handling.

The 72-hour threshold is an **operational stability horizon**. It is not an
official Limitless tournament-ended signal and it is not an HTTP cache TTL.

## HTTP cache is separate

HTTP response caching is a transport optimization. The shipped Pocket profile
uses `source.tournament_api.cache_ttl_min: 0`. That setting is separate from the
72-hour raw-reuse policy. Likewise, `scraping.cache_ttl_min` belongs to the
HTML/page acquisition path and does not control Tournament API stability.

Validated frozen evidence—not an HTTP cache entry—is the source of truth for
reproduction. Continue to [Reproducibility](Reproducibility), or return to
[Limitless Tournament API Acquisition](Limitless-Tournament-API).
