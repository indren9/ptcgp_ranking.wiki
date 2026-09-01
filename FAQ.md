# FAQ

## Does the project use the Limitless Tournament API?

For Pokémon TCG Pocket, yes: it is canonical/default. Physical Pokémon TCG is
supported, but its current source path remains page-based; Tournament API
acquisition has not yet been generalized to it.

## Is PTCGP Ranking affiliated with Limitless TCG?

No. The documented API supplies tournament evidence, but Limitless TCG does not
endorse this independent project.

## Does Limitless provide the MARS ranking?

No. Limitless provides atomic tournament evidence. PTCGP Ranking reconstructs
the metagame and matchups and computes MARS locally.

## What happened to HTML acquisition?

It was the previous Pocket acquisition path. It remains only for explicit
rollback and historical diagnostics and is not an equivalent canonical Pocket
source. Physical TCG currently continues to use its supported page-based path.

## What does the 72-hour rule mean?

It is an operational stability horizon used when deciding whether validated
immutable raw tournament payloads may be reused. It is not an official
tournament-ended signal and not an HTTP cache TTL. See [Live Freshness](Live-Freshness).

## Can a run be reproduced without network access?

Yes. Exact Tournament API OFFLINE replay starts from a frozen LIVE manifest,
validates exact raw references and hashes, makes zero network calls, and
deterministically rebuilds normalized/acquisition contracts. See
[Reproducibility](Reproducibility).

## Is MARS a tournament forecast?

No. MARS is an analytical ranking of observed evidence with explicit uncertainty
handling. Player skill, future metagame changes, and unobserved matchups remain
outside the score.

## Why is B3b public if a newer API window exists?

B3b — Everyday Wonders is the reviewed Latest Completed Meta publication. A
current production/validation window such as B4 is operational evidence, not
automatically the public completed-meta snapshot. See [Latest Completed Meta](Latest-Completed-Meta).
