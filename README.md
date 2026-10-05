# Product Manager Stack

**For PMs: turn strategy into roadmaps, specs, sprints, and the metrics to prove it shipped.** — built in-house by [Skill&nbsp;Me](https://skillme.dev/?utm_source=github&utm_medium=readme&utm_campaign=pack-product-manager-stack).

Reach for this when you own a product line and need to move from strategy to shipped, measurable outcomes without switching tools for every artifact. It carries you across the full PM loop: set OKRs, build a roadmap leadership trusts, ground decisions in personas and user flows, hand engineering crisp specs and tickets, run the sprint, then read the analytics to see if it worked. The result is a product org aligned on outcomes instead of a feature list - and a paper trail that survives the next reorg.

## Install

- **Claude, ChatGPT, Codex, Cursor (connector):** [install the whole pack from skillme.dev](https://skillme.dev/pack/product-manager-stack?utm_source=github&utm_medium=readme&utm_campaign=pack-product-manager-stack) — one connection, then ask for any skill by name.
- **As files for Codex, Cursor, or Claude Code:** `npx @skillme/cli add product-roadmap technical-spec user-persona sprint-planning okr-builder product-analytics user-flow-mapper jira-ticket-writer --target all`
- **With the skills CLI:** `npx skills add SkillMedev/product-manager-stack`
- **Manually:** copy any `skills/<slug>/SKILL.md` into `.agents/skills/`, `.cursor/skills/`, or `.claude/skills/`.

⭐ **If this is useful, star the repo** — it's how we gauge what to build next.

## Skills in this pack

- **[Product Roadmap](skills/product-roadmap/SKILL.md)** — Turns product strategy into a themed Now/Next/Later roadmap with explicit trade-offs, confidence levels, and no committed dates beyond one quarter.
- **[Technical Spec Writer](skills/technical-spec/SKILL.md)** — Writes engineering design docs and RFCs that align a team before code - TL;DR, background, goals and explicit non-goals, quantified requirements, a concrete end-to-end design with failure modes, alternatives considered, rollout plan, and open questions surfaced at the top for reviewers.
- **[User Persona Builder](skills/user-persona/SKILL.md)** — Synthesizes interview notes, surveys, support tickets, and analytics into evidence-based user personas that drive design decisions, with every claim traced to source data.
- **[Sprint Planning](skills/sprint-planning/SKILL.md)** — Facilitates sprint planning end to end - backlog refinement checks against a Definition of Ready, a one-sentence sprint goal, capacity math from velocity and PTO, story selection and team commitment, task breakdown, and flagged risks with owners.
- **[OKR Builder](skills/okr-builder/SKILL.md)** — Drafts a quarter's OKRs - an inspiring qualitative objective with 3-5 measurable key results, each with a baseline, target, and owner - plus the weekly confidence check-in and end-of-quarter grading cadence.
- **[Product Analytics](skills/product-analytics/SKILL.md)** — Stands up product analytics from decision questions backward - a north-star metric with an input-metric tree, an object-action event taxonomy with a governed tracking plan, and the priority analyses to build first: activation funnels, cohort retention curves, and feature adoption correlated with retention.
- **[User Flow Mapper](skills/user-flow-mapper/SKILL.md)** — Maps a feature's complete user flow in text notation - happy path first, then decision branches, error and empty states with recovery, edge cases, and re-engagement - and flags the top risks before design or build.
- **[Jira Ticket Writer](skills/jira-ticket-writer/SKILL.md)** — Writes ready-to-build Jira stories with user-story summaries, Given/When/Then acceptance criteria, subtasks, and story-point guidance, checked against INVEST and a Definition of Ready.

## License

MIT — see [LICENSE](LICENSE). Skills are portable `SKILL.md` files; the canonical
copies live in the [Skill&nbsp;Me catalog](https://skillme.dev/browse?utm_source=github&utm_medium=readme&utm_campaign=pack-product-manager-stack).
