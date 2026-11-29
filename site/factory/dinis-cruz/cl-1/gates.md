# Gates before every push to Site__Agent__Studio

Source: plans/2026-11-29-studio-cell.md, agent/learnings.md. Run in this order, on a clean checkout of origin/dev with full history.

1. **Clean build:** `python3 site/productions/_build/build.py`, then check `git status`: only the files you meant to change (generated pages and changes.json included). A shallow clone empties changes.json: never commit that.
2. **tools/check.sh** (all four checks; `--fast` only for text or data changes): build, link previews, quality, html-validate, axe accessibility.
3. **Size rule:** nothing over 500 KB in git. One recorded exception: three.module.min.js (749,620 bytes, Dinis 29 Nov, agent/decisions.md). Recordings (mp4, flac, m4a) do not go in git.
4. **No merge-conflict markers** under site/: `grep -rlE '^(<<<<<<<|=======$|>>>>>>>)' site` must be empty.
5. **JSON parses and agrees:** scenes.json, productions.json, pipeline.json, changes.json; every scene a version lists exists in lab/ and is registered; every film in productions.json has a pipeline.json entry.
6. **Cover rule on frame 0** (guides/how-to-brief-a-film.md, "The cover rule"): a complete frame at t = 0, the punchline as a picture, a headline readable at phone size, held for 0.5 s. Check at phone size in a grid of other posts.
7. **Label and sources checks:** every fact on screen has a public source on the page; the version and label are shown.
8. **Player changes:** a change to player.js, a lab scene or three.js moves every digest; re-sign reviews with `_build/sign_review.py` and rebuild.
9. **Push:** signed, `Agent:` and `Claude-Session:` trailers, dev only. If refused, `git fetch origin dev`, `git rebase origin/dev`, push again. Never force.
