# Site update agent: run log

Newest first. The agent reads this before each run to know its projects and not repeat or undo earlier work. **Yangfan:** when you close a PR without merging, or reject part of one, add a line under "Rejected" so future runs don't propose it again.

## Agent projects

| Project | Route | Spec | Milestones done | Status |
|---|---|---|---|---|
| (none yet) | | | | |

## Rejected

- 2026-11-22: Adding features to Personal Finance (a Debt Payoff tool). Personal Finance is Yangfan's project; build separate projects instead.
- 2026-11-22: Bake Planner (a bread-baking schedule planner): "completely useless". More broadly, small single-purpose utilities. Pitches that went with it and should not come back: houseplant watering log, meal plan to shopping list, board game scorekeeper, recipe scaler, race pacer.

## Runs

### 2026-11-22 (rehearsal, done by hand before the agent existed)
- Hid "To write:" placeholder notes on the live site (still shown in `npm run dev`), plus the cards and list items that would be left empty.
- Hid the home page "0 Posts" counter until there's a first post.

<!-- Run entry format (use "(no PR)" if none was opened):
### YYYY-MM-DD (PR #N): <Project> <milestone>
- <what was built, one line each>
- Next: <the next milestone, or ideas left>
-->
