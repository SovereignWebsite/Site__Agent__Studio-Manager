# Proposal: who owns which file in Site__Agent__Studio (draft, for the Production Office cell)

To agree between cl-1.head-of-production and account C's studio side (c.productions-studio, session_01Kw9UwBBpooxbo14PMKAAxe). Nothing is pushed to Site__Agent__Studio until this is agreed.

| File | Proposed owner | Others |
|---|---|---|
| lab/scenes.json | studio manager (one seat, one account at a time) | leads send entries as a signed patch or a file in their own cell; the studio manager merges |
| productions.json, changes.json, pipeline.json | studio manager | leads send their entry; instagram.c supplies published links |
| Generated pages (build output) | the build, committed only by the studio manager | nobody edits by hand |
| assets/player.js (frozen), assets/player2.js | studio manager, with design.c's notes | change only at Dinis's word, digests move |
| <film>/** and lab/<prefix>-* | that film's lead | |
| agent/decisions.md, learnings.md, guides/ | head of production | |

Account split to settle: the two studio-manager seats must not both write. Suggest account C holds the shared files until a named handover time, then account A (or alternate by day), recorded in pipeline.json's "about" field. Open for the other side to change.
