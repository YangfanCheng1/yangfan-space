# Spec: periodic site update agent

| | |
|---|---|
| **Status** | Approved 2026-11-22 (dry run first, then scheduled) |
| **Agent instructions** | [`docs/agent/INSTRUCTIONS.md`](../agent/INSTRUCTIONS.md) |
| **Run log** | [`docs/agent/LOG.md`](../agent/LOG.md) |

## 1. Goal

An agent that grows yangfanc.com with projects that are genuinely useful and impressive. It pitches bold ideas, Yangfan picks one, and it builds the pick the way Personal Finance was built (spec first, then one milestone per run). Yangfan stays in control of what gets built and what goes live.

## 2. Decisions

| # | Question | Decision |
|---|---|---|
| 1 | How changes reach the site | **Pull request, reviewed by Yangfan.** The agent never pushes to `main` or deploys. Yangfan merges, then deploys with `deploy/deploy-site.sh`. |
| 2 | Scope | **The agent's own projects, on any topic.** Personal Finance and Yangfan's workbench ideas are hands off. |
| 3 | Personal content | **Off-limits.** The agent never writes in Yangfan's voice or invents facts about Yangfan; it lists missing content under "For you". |
| 4 | Ambition | **One milestone of a real app per run** (the first milestone of a new project must already be usable). The first dry run, limited to small polish, produced only a layout fix; that was too little. |
| 5 | Where it runs | A scheduled Claude Code routine in the cloud, on the GitHub repo `YangfanCheng1/yangfan-space`. Yangfan's PC doesn't need to be on. |
| 6 | Report | The PR description (format in the instructions), plus a line in `docs/agent/LOG.md`. |
| 7 | Memory between runs | `docs/agent/LOG.md`: the agent's projects and their milestones, what each run did, and ideas Yangfan rejected. |
| 8 | Infrastructure | Off-limits: `deploy/`, Docker, nginx, Google Cloud. |
| 9 | Removing things | **Add and improve only.** The agent never deletes features, pages, sections or content; reworking something in place is fine if everything it did still works. |
| 10 | Agent project pages | Each agent project gets a project card and page, marked "Built by the site agent — to rewrite in my own voice", with factual text only. |
| 11 | Choosing projects | **Pitch first, Yangfan picks.** A pitch run proposes 3–5 bold ideas in a PR; Yangfan ticks one; build runs follow. Changed 2026-11-22 after the agent's own picks (a Debt Payoff tool, then Bake Planner) were judged useless. |
| 12 | What projects may use | **Anything:** browser-only, live public data, AI (Claude API via a small server piece), or a backend. The agent writes the code; Yangfan sets up keys and cloud services. |

## 3. Rollout

1. **Dry run:** run the agent once locally in an isolated copy of the repo, with no push. Review its judgment and its report, and tighten the instructions.
2. **Schedule:** a weekly routine. Each run opens one PR.
3. **Review after about four runs:** frequency, scope, and whether any category (e.g. accessibility fixes) can be trusted to merge without review.
