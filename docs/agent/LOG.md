# Site update agent: run log

Newest first. The agent reads this before each run to know its projects and not repeat or undo earlier work. **Yangfan:** when you close a PR without merging, or reject part of one, add a line under "Rejected" so future runs don't propose it again.

## Agent projects

| Project | Route | Spec | Milestones done | Status |
|---|---|---|---|---|
| Edit Storm | `/edit-storm` | on branch `agent/2026-11-22-edit-storm` (not merged) | M1 | **Parked** 2026-11-23: well built, but Yangfan judged it impressive rather than useful ("that just means how many edits are made for a Wikipedia page"). |

## Liked, for later

Ideas Yangfan liked but hasn't picked yet. A pitch run may offer one again as it is (and say so), but shouldn't pitch close copies of it as new ideas.

- 2026-11-22: Upgrade Brief (pitch 2026-11-22, idea 3). Waiting until Yangfan has an Anthropic API key.

## Rejected

- 2026-11-22: Adding features to Personal Finance (a Debt Payoff tool). Personal Finance is Yangfan's project; build separate projects instead.
- 2026-11-22: Bake Planner (a bread-baking schedule planner): "completely useless". More broadly, small single-purpose utilities. Pitches that went with it and should not come back: houseplant watering log, meal plan to shopping list, board game scorekeeper, recipe scaler, race pacer.
- 2026-11-23: Ideas that are impressive but that Yangfan wouldn't personally use, such as Edit Storm (a live dashboard of Wikipedia edit spikes).

## Runs

### 2026-11-22 (no PR, dry run): Pitches
- Pitched four ideas in `docs/agent/pitches/2026-11-22.md`: Edit Storm (live Wikipedia breaking-news radar), Blunder Gym (chess drills from your own games), Upgrade Brief (what dependency upgrades will break in your code), Filing Redline (year-over-year redline of company annual reports).
- Considered and cut: system design simulator, satellite pass finder, sunset quality forecast (each already has several good free tools); code review trainer (exists, and overlaps Upgrade Brief's audience); Postgres query-plan visualiser (PEV2 and pgMustard cover it); Hacker News thread summariser and arXiv digest (crowded); repository history animation (used once, not again); microphone intonation trainer (tuner apps cover most of it).
- Next: waiting for Yangfan to tick one idea.

### 2026-11-22 (rehearsal, done by hand before the agent existed)
- Hid "To write:" placeholder notes on the live site (still shown in `npm run dev`), plus the cards and list items that would be left empty.
- Hid the home page "0 Posts" counter until there's a first post.

<!-- Run entry format:
### YYYY-MM-DD (branch agent/...): <Project> <milestone, or "Pitches">
- <what was built, one line each>
- Next: <the next milestone, or ideas left>
-->
