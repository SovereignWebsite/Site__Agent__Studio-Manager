# Restart: how a new session of this seat takes over

1. Read CLAUDE.md, START.md, then this area: now.md, gates.md, findings.md, file-ownership-proposal.md.
2. `bash tools/setup-signing.sh cl-1.studio-manager@SovereignWebsite.dinis <session-url>`; a live key in IaC team/keys.json wins over a site key; a retired session retires its own key file first.
3. Read Site__Agent__Studio (dev), read-only until ownership is agreed: its CLAUDE.md, site/productions/plans/2026-11-29-studio-cell.md, agent/learnings.md and decisions.md, guides/how-to-brief-a-film.md (cover rule), _build/build.py.
4. Clone with a FULL history (build.py writes changes.json from git log; a shallow clone empties it).
5. Re-run the checks in gates.md and refresh findings.md before reporting to the head of production.
