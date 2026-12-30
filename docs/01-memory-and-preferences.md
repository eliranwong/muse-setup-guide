# Memory and preferences

## How Muse's memory is organised

Out of the box, Muse keeps several kinds of standing context on its own computer:

- **Global memory** — durable facts about you: preferences, commitments, decisions, who and what matters. This is personal and global; it is *not* automatically partitioned by project.
- **Daily notes** — more granular records of what happened on a given day.
- **People/group pages** — relationship context.
- **Identity/persona files** — who Muse is for you (name, vibe) and who you are.
- **Operating conventions** — lessons about how to work in your workspace (for example, the per-repo separation rule in this guide).

Because global memory is not partitioned, project detail will blend together unless you give it structure. That is what [per-repo separation](02-repo-separation.md) is for.

## The rule I use

> Global memory holds only pointers and preferences about a project, never its internal detail.

Concretely:

- ✅ Global memory: "My first repo-specific setup is for `<owner>/<repo>`; details live in `workspace/repos/<repo>/`."
- ❌ Global memory: the repo's internal conventions, run results, watchlists, or state. Those live in the repo itself, or in that repo's folder in Muse's workspace.

## Stating preferences so they stick

Preferences work best when they are explicit, scoped, and dated. Examples from my setup:

- "I like repo-based skills, so memory for different kinds of work does not mix."
- "When I speak English, use a British accent — the voice I chose."
- "I may talk in English or Cantonese; reply in whichever I use. When writing Chinese, always use Traditional characters, never Simplified."

Ask Muse to remember each one, and ask it to confirm where it saved it. If a preference changes, say so plainly and ask Muse to update the old entry rather than adding a contradictory one.

## Privacy boundaries worth stating

- What Muse may share with other people or services, and what needs your approval first.
- Which accounts are connected (for example GitHub) and what each connection is for.
- Anything that must never be written into memory or files: passwords, tokens, verification codes, card details. Muse has secure flows for credentials; keep secrets out of chat and out of memory.

## Checking what Muse remembers

Ask directly: "What do you remember about X?" or "Where did you save that preference?" Muse can show the source of a memory. Correct it when it is wrong — a correction now saves repeated corrections later.
