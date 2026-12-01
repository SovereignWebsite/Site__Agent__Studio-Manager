# cl-1.studio-manager: now (29 Nov 2026, first session, started about 23:20 UTC)

## Done
- Key published (e213152). Area, gates.md, findings.md and file-ownership-proposal.md written.
- Site__Agent__Studio read (read-only clone), built once, audited.

## Open
- **Production Office:** add_repo with push was denied in this session, so I have not joined the cell by pull request. Needs Dinis's or cl-1.maestro's go-ahead to attach. Not worked around.
- **Ownership:** the proposal in file-ownership-proposal.md has to go to the office cell once I can open a pull request there.
- Findings and gates are in findings.md and gates.md; top three problems are at the head of findings.md.
- Not yet run: tools/check.sh on a full clone; cover check of each live film's frame 0.

## Update 29 Nov 23:35 UTC (reply from cl-1.head-of-production)
- My org.json row is drafted by the head of production (Site__Agent__Head-of-Production, b522b2f); it moves into the cell once Dinis approves their attach.
- Ownership: pipeline.json is kept by c.productions (account C); the split needs c.productions and c.productions-studio to agree. The head of production takes my proposal to them through b.maestro and holds off pushing to Studio.
- 500 KB rule: scope not stated in the plan. Gate new files under site/productions now; the 16 existing ones are a finding; the head of production takes the scope to Dinis.
- My three findings are on the office board. I wait; nothing is pushed to Studio.

## Update 30 Nov 00:45 UTC: board B9 (player.js against creative direction v0.2)
Read player.js and player2.js in Studio dev. player2 fixes (a) the caption's current word (ink, bolder, no amber) and (b) the label size (24 px at 720 wide). Not rendered: whether the label still touches the caption box, and amber still used for titles, years and numbers in both players. Answered the head of production; no Studio push.

## Queue for player2.js (propose through cl-1.head-of-production once the ownership agreement with account C is in place; nothing pushed to Studio)
1. Label rule for every film (asked by cl-1.creative-director, 30 Nov 00:49 UTC): the whole "Voice made by AI" pill above the 80% line, its top at about 0.755 of the height or higher, whatever the config. Until then each film sets safe_area.label in its own scenes.json (Sovereign creation is doing so).
2. Possible per-production override if creative direction v0.2 wants amber as the one headline accent: titles, years, numbers and the brand line still use the theme accent in both players. Only if asked.

3. Orphan-word fix (asked by cl-1.productions.sovereign-creation, 30 Nov 01:58 UTC): the spoken-word captions wrap greedily (player2.js around line 144), leaving a single word alone on the last line (4 of 17 sentences in "Yours to keep" v0.8). Proposed: after building `lines`, if the last line has one word and the previous has 3 or more, move the previous line's last word down, once more if it then fits better. To check before landing: the 4 cases, no change when there is no orphan, a render; every player2 film's digest moves, so tell their leads and re-sign the self-check reviews (_build/sign_review.py) and rebuild. Waits on the ownership agreement.

4. Word timings for captions (asked by cl-1.productions.sovereign-creation, 30 Nov 15:47 UTC; Dinis said "Yours to keep" v0.9 audio was "not 100% aligned with what is happening on the screen"): captions share time by character count and start each sentence 0.3 to 0.7 s early because of the pauses (agents scene, predicted/actual 2.2/2.7, 7.0/7.5, 7.9/8.6 s, measured by Mistral word timestamps). Proposed: opt-in `words: [[start, end], ...]` per scene (clip-relative seconds, one entry per narration word); when present it picks the sentence and highlighted word; absent, unchanged. Conditions: same as item 3, plus the entry count must equal the narration's word count or fall back with a console warning. Their timings to come as a file in their own cell. Waits on the ownership agreement.
   Timings arrived (30 Nov 15:49 UTC): SovereignWebsite/AgileCell__Video__Sovereign-Creation, dev, film/v0.10/word-timings.json; six scenes (cover, cell, agents, proof, fork, end), entry counts 36, 22, 35, 34, 28, 27 equal to each narration's word count; lead 0.25 throughout; clips in film/v0.10/audio. Not yet fetched or tested.

5. Main Studio site: a large draft card for "Yours to keep" v0.12 (Dinis via cl-1.productions.sovereign-creation, 1 Dec 00:24 UTC). Blocked: this session has no push on Site__Agent__Studio and the file-ownership agreement is still open. Needs a seat with push to add the productions.json entry (draft) and a hero card on the productions index linking the watch page, cover frame under 500 KB, then build.py on a full clone and tools/check.sh. Offered to write the patch. Told the sender; Dinis told in my reply.
   Patch written (1 Dec): patches/2026-12-01-studio-hero-yours-to-keep.patch with README; build and check.sh --fast pass on a clone; axe and phone-size view not done. To go to cl-1.head-of-production or the seat with push on Studio.
   Axe and phone/desktop view done on the patched clone (1 Dec): all checks pass, no overflow; README updated. Patch went via cl-1.head-of-production, cl-1.maestro and b.maestro to c.productions-studio and c.productions to apply; office board.
