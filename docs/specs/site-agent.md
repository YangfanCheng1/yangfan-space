# Spec: periodic site update agent

| | |
|---|---|
| **Status** | Approved 2026-11-22 (dry run first, then scheduled) |
| **Agent instructions** | [`docs/agent/INSTRUCTIONS.md`](../agent/INSTRUCTIONS.md) |
| **Run log** | [`docs/agent/LOG.md`](../agent/LOG.md) |

## 1. Goal

An agent that improves yangfanc.com on a schedule. Each run, it reviews the live site and the code, picks a few worthwhile changes, makes and verifies them, and reports back. Yangfan stays in control of what goes live.

## 2. Decisions

| # | Question | Decision |
|---|---|---|
| 1 | How changes reach the site | **Pull request, reviewed by Yangfan.** The agent never pushes to `main` or deploys. Yangfan merges, then deploys with `deploy/deploy-site.sh`. |
| 2 | Scope | The portfolio site **and** the Personal Finance app. |
| 3 | Personal content | **Off-limits.** The agent never writes in Yangfan's voice or invents facts about Yangfan; it lists missing content under "For you". |
| 4 | Ambition | **One meaningful feature or improvement per run, chosen by the agent** (e.g. a new Personal Finance capability, an interactive site feature, a reworked section, a workbench app), plus up to two small fixes. Changed 2026-11-22 after the first dry run produced only a small layout fix. |
| 9 | Removing things | **Add and improve only.** The agent never deletes features, pages, sections or content; reworking something in place is fine if everything it did still works. |
| 5 | Where it runs | A scheduled Claude Code routine in the cloud, on the GitHub repo `YangfanCheng1/yangfan-space`. Yangfan's PC doesn't need to be on. |
| 6 | Report | The PR description (format in the instructions), plus a line in `docs/agent/LOG.md`. |
| 7 | Memory between runs | `docs/agent/LOG.md`: what each run did, ideas left over, and ideas Yangfan rejected. |
| 8 | Infrastructure | Off-limits: `deploy/`, Docker, nginx, Google Cloud. |

## 3. Rollout

1. **Dry run:** run the agent once locally in an isolated copy of the repo, with no push. Review its judgment and its report, and tighten the instructions.
2. **Schedule:** a weekly routine. Each run opens one PR.
3. **Review after about four runs:** frequency, scope, and whether any category (e.g. accessibility fixes) can be trusted to merge without review.
