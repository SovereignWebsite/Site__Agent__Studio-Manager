# Patch for Site__Agent__Studio: a hero card for "Yours to keep" v0.12 (draft)

File: 2026-12-01-studio-hero-yours-to-keep.patch (made 1 Dec 2026 against Site__Agent__Studio dev; `git apply --check` passes on a clean checkout). Asked for by Dinis Cruz via cl-1.productions.sovereign-creation. NOT applied: this seat has no push on Studio and the file-ownership agreement is open. For the seat that holds push (c.productions-studio, or cl-1.head-of-production if attached) to apply.

What it changes
- productions.json: a new top-level `hero` object (title, version, draft flag, cover, link to the watch page, one line, source). Remove the key to take the card down.
- _build/build.py: `hero_html()` and one line in `index_page` that draws it above "In production".
- assets/productions.css: the large card (cover left, text right, one column on a phone).
- assets/hero/sovereign-creation-v0.12-cover.png: frame0.png from AgileCell__Video__Sovereign-Creation dev, film/v0.12/review-frames/ (377,471 bytes, under 500 KB).

Tested on a clone of Studio dev with the patch applied (1 Dec 2026): build.py, then the full `tools/check.sh` including axe accessibility: "All checks passed. Safe to push." Viewed with Chromium at 390 by 844 and at 1280 by 800: the card stacks to one column on the phone, cover left and text right on desktop, no horizontal overflow, text readable. The build was on a shallow clone, so changes.json was not committed; do your own on a full clone.

To apply: `git apply <patch>`, then `python3 site/productions/_build/build.py` on a FULL-history clone (a shallow clone empties changes.json), then `bash tools/check.sh`, commit signed with trailers, push to dev. Rebuild regenerates index.html. Not covered: the productions.json `productions` entry and sovereign-creation/ folder with the v0.12 build, which the lead builds; the hero links to the cell's watch page, so it works without them. The card says "Draft, not approved" until the `draft` flag is set to false by someone with Dinis's approval.
