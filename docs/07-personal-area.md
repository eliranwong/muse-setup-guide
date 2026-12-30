# Personal area: same separation, no repo

The per-repo structure ([docs/02-repo-separation.md](02-repo-separation.md)) works so well for code that the natural next question is: should personal life management get its own repository too?

My answer, after thinking it through with Muse: **no — a scoped personal area in Muse's workspace, deliberately not a git repo.** This page explains the rationale and the setup, so you can judge whether the same applies to you.

## Why not a repo for personal things

A repository earns its structure in the code case for specific reasons, and none of them hold for personal affairs:

1. **No external source of truth to defer to.** A code repo contains instructions, skills and history that other agents also read; Muse's job is to follow them fresh each run. Your personal affairs have no such artefact — Muse *is* the record keeper. A repo would be a copy of Muse's memory, maintained for nobody.
2. **Git is the wrong tool.** Version history of "dentist appointment moved" is noise. Personal management needs current state, reminders and follow-through — which Muse's memory, goals/tracking, scheduled checks and Spaces already provide. Commits add ceremony without adding safety.
3. **Privacy surface.** A repo means another copy of personal detail on GitHub, another deploy key to manage, another thing that must stay private forever. Muse's workspace is already persistent, private and scoped to you. Every extra copy is extra exposure.
4. **Capture friction.** Personal management works when capture is effortless: you say it, Muse remembers and acts. If every update implies a commit and a push, you will stop telling Muse things — and an unmaintained system is worse than a simple one.

## When a personal repo *would* make sense

- You want versioned documents you edit yourself in an editor, with real history.
- You want to share the material with family or collaborators via GitHub.
- You want an archive that is independent of Muse and survives leaving the product.

If any of those matter to you, create a **private** repo and register it like any other ([docs/04-git-access.md](04-git-access.md) — remember Muse cannot create it for you). The point is to choose deliberately, not by analogy with code.

## The setup: a personal area

Same separation principle as repos — *memory for different kinds of things should not mix* — with lighter machinery:

```
workspace/personal/
  README.md     the rules (below)
  health/       appointments, records summaries, fitness
  finance/      budgets, bills, subscriptions, renewals, deadlines
  home/         household, devices, maintenance, deliveries
  family/       family matters, occasions, gifts
  admin/        documents, memberships, travel admin
  notes/        anything that does not fit a domain yet
```

Adapt the domains to your life; the list matters less than the boundaries.

### Rules that make it work

- **Detail lives in the personal area; global memory holds pointers only.** Exactly the repo rule: Muse's global memory records preferences, commitments and where things live — not bulk personal detail. This keeps the always-loaded context small and prevents personal detail leaking into unrelated work.
- **Personal and repo context never blend.** A trading rule does not belong in `finance/`, and a family occasion does not belong in a repo's notes. If a future session is unsure which scope something belongs to, it should ask.
- **Capture is effortless, filing is Muse's job.** You say "car insurance renews in March"; Muse files it under `finance/`, and if it has a deadline, creates a tracked item or a scheduled reminder. You never maintain the filing system yourself.
- **Deadlines become tracked items; watchable things get scheduled checks.** The folder is the record, not the reminder system. Anything that must not be forgotten needs an active mechanism, not just a note.
- **No empty placeholders.** Each domain gets its notes file when its first real item arrives. Structure should follow content, or it becomes bureaucracy you have to maintain.
- **No sensitive identifiers.** Account numbers, government IDs and credentials are never stored in the personal area (or in memory). Record only *where* such things live — "passport in the safe", "policy number in the insurer's app" — never their values.
- **Surprises stay surprises.** Gifts and plans for other people are filed so they do not surface in anything those people might see.
- **A repeatable workflow may earn a skill later.** If a weekly review or monthly finance check becomes a real routine, that is when an adapter-style skill is worth creating — not upfront, on speculation.

## How to set it up

One prompt is enough (also in [examples/prompts.md](../examples/prompts.md)):

> Set up a personal area for my personal things management, separate from repo work and deliberately not a git repo: a `workspace/personal/` folder with domain subfolders (health, finance, home, family, admin, notes) and a README with the rules — personal detail there, pointers only in global memory, never blended with repo work, no sensitive identifiers stored. Record it as a standing convention.

Then just start using it: the first real item you mention creates the first domain note, and the structure grows from use rather than from planning.
