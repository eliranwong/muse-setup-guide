# Copy-paste prompts

Prompts I used (or close paraphrases) to set this up. Adapt names, languages and preferences to yours. Show Muse this repository first if you want it to follow the same structure.

## Preferences

> I like working with repo-based skills, so memory for different kinds of work does not mix. Please remember that, and keep repo-specific context scoped to that repo's skill, folder and notes rather than blending it into general memory.

> Sometimes I will talk to you in English and sometimes in Cantonese. Reply in whichever language I use. When writing Chinese, always use Traditional characters, never Simplified. Please remember these preferences.

> When I speak to you in English, make sure it is a British accent — the voice I chose.

## Per-repo structure

> Set up a per-repo structure for my repos: one folder per repository under `workspace/repos/<repo>/` with `REPO.md`, `notes/`, `runs/` and `clone/`, a registry README with the rules, a template identity card, and one adapter skill per repo under `workspace/custom-skills/<repo_snake_case>/`. Global memory should hold only pointers and preferences, never repo detail.

## Adding a repo

> Add `<owner>/<repo>` to my per-repo structure. Treat `<canonical folder>` in the repo as the source of truth; do not duplicate its skill set. Create its folder and adapter skill, update the registry, and verify you can find the skill.

## Git access

> Connect GitHub first, then verify you can search my repositories, including private ones, and read a file from a private repo.

> For you to be able to git clone, pull and push `<owner>/<repo>`, what should I do? Generate a dedicated deploy key for this repo only and walk me through adding it with write access. Then clone it into its `clone/` folder and verify branch, latest commit and clean tree.

## Creating a new repo

> Create a new repository documenting `<topic>` so I can share it. Draft the files first and attach a zip for my review; keep examples generic. I understand you cannot create the repo itself — tell me exactly what to click, and once I have created the empty repo, push the content, verify it, and report the commit hash.

## Testing a workflow

> Test the `<skill-name>` skill in `<repo>`. Start with a pilot of the first step only, then stop for my review. Attach the report files in chat when you report back — a path on your computer is not enough.

> Continue with steps `<range>`, then stop for review. Do not commit or push yet.

> Continue all the rest of the `<skill-name>` run, complete the post-steps, and push all results. Fetch first, stage only this run's files, verify the push, and report the commit hash with a zip of everything attached.

## Personal area

> Set up a personal area for my personal things management, separate from repo work and deliberately not a git repo: a `workspace/personal/` folder with domain subfolders (health, finance, home, family, admin, notes) and a README with the rules — personal detail there, pointers only in global memory, never blended with repo work, no sensitive identifiers stored. Record it as a standing convention.

## Dashboard Space

> Build me a personal-area dashboard Space: my six personal domains (health, finance, home, family, admin, notes), an Upcoming summary of overdue and due-within-7-days items, add/edit/complete/delete for items with title, domain, optional due date and note, starting empty with no invented data, and a home-screen widget view of the upcoming count.

## Pull before every run

> Record in this repo's adapter skill: pull before every run. Other agents work on this repo from different devices, so check the clone is clean, fetch and fast-forward pull before running any skill; if dirty, diverged or conflicting, stop and report instead of merging or overwriting. Re-check before any approved commit/push and stage only that run's paths.

## Skill launcher Space

> Build me a launcher + results Space for this repo: a searchable catalog of its skills generated from their front matter (deduplicated, grouped, favourites pinned, most-used workflow first), a run panel per skill that queues a structured run request, and a results home showing the latest run per result kind from the repo. Creating a request must trigger you immediately (event-driven, no polling, no approval round-trip — my entry is the instruction; push follows the flag I set). For meta-skills, publish progressively: Live checklist in the Space, batch commit/push, and attach each completed batch's actual report files in chat as they land — headlines alone are not delivery.
