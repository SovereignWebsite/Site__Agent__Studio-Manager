# What is broken or racing in the shared files (read 29 Nov 2026 about 23:30 UTC, Site__Agent__Studio dev, read-only)

Checked: build.py run on a clone, JSON parses, conflict markers, file sizes, cross-file consistency. Not checked yet: tools/check.sh (needs the repository's .github CI and a full clone), frame 0 of each film.

## Top three
1. **build.py rewrites changes.json from git log, so a build on a shallow checkout empties it** (362 lines became 4 in my run). Any agent or CI job that builds on a shallow clone and commits the result wipes the change history. Needs a guard in build.py (refuse to write if history is shallow) and a line in every lead's brief.
2. **pipeline.json is stale and inconsistent.** It says updated 21:40 UTC; changes.json has entries to 23:29 UTC. `not-an-ai-video` is in productions.json with five versions (v0.1 to v0.5) but pipeline.json still lists it as "brief, waiting for Dinis's word to conductor.c" under upcoming and has no entry in films. web-summit-galaxy is "building" although case studies say dormant. The cells that now exist (crm-for-cells, locked-in-code, publish, sgit, abp-film) are only partly reflected.
3. **The scene registry and the film scenes disagree.** lab/scenes.json lists 60 scenes, all present. But 11 lab directories are not registered (notai-ask, notai-batteries, notai-cover, notai-endcard, notai-fix, notai-making, notai-people, notai-same, notai-style, build-kit, and hf-assets which is assets, not a scene), yet not-an-ai-video v0.1 to v0.5 reference notai scenes in their own scenes.json. So either the registry is optional for some films or entries are missing: a lead and I need to settle which, before the next lead pushes a version that lists a scene before it exists (the 29 Nov build failure).

## Also
- **Size rule:** 16 files under site/ exceed 500 KB, mostly outside productions (account C drafts and notes: flac, m4a, a 3.0 MB preview.mp4 in site/accounts/c/drafts/2026-11-27__whose-website-characters/; account F decks incl. a signed-score.m4a). In productions: only three.js (recorded exception) and lab/hf-assets/sr11-lantern.glb at 443 KB, under the limit. Question for the head of production: does the 500 KB rule cover the whole site or only site/productions? Dinis's decision that recordings stay out of git suggests the mp4 should go.
- **Merge-conflict markers:** none under site/ today.
- **JSON:** all four shared files parse.
- **Reviews:** build.py reports "approved: False" for every version's self-check review in my run; confirm whether that is expected before treating it as a gate.
- **Races (structural, from the plan and learnings):** six or more leads write the same four shared files; build.py also regenerates pages, so any two pushes conflict on generated output. The fix is file ownership plus a merge-through-one-seat flow (file-ownership-proposal.md).
- **Access:** this seat can read Site__Agent__Studio but add_repo with push was denied for the Production Office; I have not tried to work around it.
