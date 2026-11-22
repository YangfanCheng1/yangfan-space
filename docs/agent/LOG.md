# Site update agent: run log

Newest first. The agent reads this before each run so it doesn't repeat or undo earlier work. **Yangfan:** when you close a PR without merging, or reject part of one, add a line under "Rejected" so future runs don't propose it again.

## Rejected

- (none yet)

## Runs

### 2026-11-22 (rehearsal, done by hand before the agent existed)
- Hid "To write:" placeholder notes on the live site (still shown in `npm run dev`), plus the cards and list items that would be left empty.
- Hid the home page "0 Posts" counter until there's a first post.
- Ideas left: the teal "Now" panel on Home has a large empty middle at desktop width; "Featured projects" with one project leaves two thirds of its row empty.

<!-- Entry format (use "(no PR)" if none was opened):
### YYYY-MM-DD (PR #N)
- <change, one line each>
- Ideas left: <one line>
-->
