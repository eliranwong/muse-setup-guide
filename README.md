# My Muse setup

A practical guide to how I set up [Muse](https://muse.ai), Meta's personal AI agent, so it works the way I like — especially for software repositories. Friends are welcome to follow it, adapt it, or steal the parts that fit.

This is not official documentation. It is one person's working setup, written down and kept updated as the setup evolves, in the hope it saves you some trial and error.

## The ideas in one page

1. **Memory has layers, and layers should not mix.** Muse keeps a global memory about you (preferences, commitments, who matters). Project detail does not belong there. Each project gets its own scoped home, so rules from one kind of work never leak into another.
2. **The repository is the source of truth.** If a repo already contains instructions, skills, or conventions (for example an `AGENTS.md` and a skills folder), Muse should read them fresh each run — not rely on a remembered or copied version that will drift.
3. **One adapter skill per repo.** Instead of duplicating a repo's skill set for Muse, create one small "adapter" skill in Muse's workspace that points at the repo, translates tool names, and records the guardrails. See [docs/03-adapter-skills.md](docs/03-adapter-skills.md).
4. **Real git access, least privilege.** Connect GitHub for API access, and for repos Muse actively works in, add a dedicated deploy key (one per repo, write access only where needed) so Muse can clone, pull, commit and push like other coding agents. See [docs/04-git-access.md](docs/04-git-access.md).
5. **Preferences are stated once, remembered, and applied.** Language, script, voice, approval rules — tell Muse explicitly and ask it to remember. See [docs/05-language-and-voice.md](docs/05-language-and-voice.md).
6. **Personal life gets a personal area, not a repo.** Same separation principle, lighter machinery: scoped domain folders in Muse's workspace, pointers only in global memory. A git repo would add privacy surface and capture friction without the benefits it brings to code. See [docs/07-personal-area.md](docs/07-personal-area.md).
7. **Spaces are where work lives.** Chat instructs; Spaces persist. A dashboard Space over the personal area (or over repo results) answers "what needs me?" at a glance, starting empty and honest. See [docs/08-spaces-and-dashboards.md](docs/08-spaces-and-dashboards.md).
8. **Every repo gets the same dashboard.** A launcher/results Space per repo — searchable skills, live progressive results with readable files, whole-repo tree with local-change badges, refresh/pull button — built from one reusable pattern skill so each new repo is consistent. Event-driven start, local-first reading (unpushed files included), progressive delivery of actual files, not headlines. See [docs/09-repo-dashboard.md](docs/09-repo-dashboard.md).
9. **Approval before outward actions.** Muse asks before committing/pushing, messaging people, spending money, or deleting things — unless you explicitly asked in that request, or set it in the request itself (a dashboard launcher entry is an instruction; push can default to Yes per run). Divergence still stops a push for your decision. See [docs/06-working-agreements.md](docs/06-working-agreements.md).

## How to use this guide

You do not need to copy files by hand. The fastest route is to show Muse this repository and ask it to set you up the same way, adapting names and preferences to you. [examples/prompts.md](examples/prompts.md) collects copy-paste prompts for each step.

## Quickstart checklist (least friction)

1. **Connect GitHub** and have Muse verify it can see your repos, including private ones. ([step by step](docs/04-git-access.md#step-by-step-connect-and-verify))
2. **State your preferences once** — repo separation, language/script, voice, approval rules — and ask Muse to remember them. ([docs/01](docs/01-memory-and-preferences.md), [docs/05](docs/05-language-and-voice.md))
3. **Ask Muse to set up the per-repo structure** and register your first repo with an adapter skill. ([docs/02](docs/02-repo-separation.md), [docs/03](docs/03-adapter-skills.md))
4. **Add a deploy key** for that repo so Muse can clone/pull/push — two minutes, one tick-box people miss. ([step by step](docs/04-git-access.md#step-by-step-add-a-deploy-key-for-an-existing-repo))
5. **Pilot before scaling:** run one small step of a workflow, review the attached files, then authorise the rest. ([docs/06](docs/06-working-agreements.md))
6. **New repo?** Muse cannot create it for you — create the empty repo yourself, Muse pushes the content. ([step by step](docs/04-git-access.md#step-by-step-new-repo-claude-pushes-the-content))
7. **Build the repo dashboard** from the reusable pattern: launcher, live results, repo tree, local file reader, refresh/pull. Test with one real run you need. ([docs/09](docs/09-repo-dashboard.md))
8. **Personal area + dashboard** for life management, deliberately not a repo. ([docs/07](docs/07-personal-area.md), [docs/08](docs/08-spaces-and-dashboards.md))

Copy-paste prompts for every step are in [examples/prompts.md](examples/prompts.md).

Suggested order:

1. [Memory and preferences](docs/01-memory-and-preferences.md) — what Muse remembers, and where.
2. [Per-repo separation](docs/02-repo-separation.md) — the folder structure and registry.
3. [Adapter skills](docs/03-adapter-skills.md) — one small skill per repo, no duplication.
4. [Git access](docs/04-git-access.md) — GitHub connector vs. deploy-key clone.
5. [Language and voice](docs/05-language-and-voice.md) — bilingual use, script, accent.
6. [Working agreements](docs/06-working-agreements.md) — approvals, verification, file delivery, long runs.
7. [Personal area](docs/07-personal-area.md) — why personal management is not a repo, and the scoped-folder setup instead.
8. [Spaces and dashboards](docs/08-spaces-and-dashboards.md) — static vs. fullstack Spaces, the personal-area dashboard, and the rules that keep them useful.
9. [Repo dashboard](docs/09-repo-dashboard.md) — one generalised dashboard pattern for every repository, with the failure lessons baked in.

Templates you can copy live in [templates/](templates/), including the ready-made [repo_dashboard skill](templates/skills/repo_dashboard/SKILL.md) Muse uses to build each repo dashboard consistently.

## What this setup assumes

- You use Muse with its own persistent workspace/computer (files survive between conversations).
- You work on one or more GitHub repositories, possibly alongside other agents (Cursor, Antigravity, Codex, Grok, …) that already have their own instruction/skill folders in those repos.
- You prefer explicit boundaries: which repo is in scope, what may be pushed, what must stay private.

Adapt freely. If a rule here does not match how you work, change it — the point is that the rules are written down where Muse can read them, not that they match mine.
