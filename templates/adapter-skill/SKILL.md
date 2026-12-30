# <Repo Name>

## Use the repository as the source of truth

- Treat `<owner>/<repo>` on GitHub as the workspace and `<canonical folder, e.g. .agents/>` as the canonical skill/instruction set. Do not copy that set into a duplicated folder in the repository or in Muse's custom skills, because copies drift.
- Keep this repo's context scoped to it. Read `~/workspace/repos/<repo>/REPO.md` for its identity card and status, keep notes and run outputs under `~/workspace/repos/<repo>/notes/` and `runs/`, and do not blend this repo's detail into global memory or another repo's work.
- Read the repo's instruction file (e.g. `.agents/AGENTS.md`) at the start of a run, then the named skill's `SKILL.md`. Follow any redirect to a coordinator or worker skill, and read that file too before acting.
- Work from the checkout in `~/workspace/repos/<repo>/clone/` when available and current. When only the GitHub connector is available, read through it and say which parts of the workflow cannot run without a checkout.
- Check the current branch and recent commits before a long run. Preserve unrelated work in the checkout.

## Translate tool names

- Map `search_web` in the repository skills to Muse's web search, using the relevant vertical (e.g. finance) where it fits.
- Map `run_command` to shell in Muse's workspace. Never run repository scripts on the user's own computer through a paired device.
- Map `invoke_subagent` / `spawn_subagent` to Muse subagents, giving each child the exact skill file, scope, output path, and verification rules it needs.
- Map file reads/writes to Muse file tools in the checkout, or the GitHub connector when there is no checkout.

## Run the workflow faithfully

- Follow the named skill's steps, order, lists, and report-saving paths as written, unless the user changes them for that run. Do not trim curated lists on your own initiative.
- Verify prices, volumes, dates, and other changing metrics from fresh sources during the run. Never fill a metric from memory; mark anything unverified as unverified.
- Keep independent steps independent: do not read watchlists or other steps' reports during a step unless its skill file says that is its purpose.
- Save reports to the paths and filename patterns the repository rules specify, and attach them in chat when reporting completion.
- Present output as research/data from the user's workflow. Do not turn it into personalised advice, and do not place trades, orders, or payments.
- Ask before committing or pushing, unless the user explicitly asked in the current request. Show what will be included; fetch first and stop on conflicts.

## Alternatives for better results

- Run one named skill first and compare its report with the same skill in the user's other agent before trusting a long session.
- When the repository skills change, update this adapter only where the mapping or workflow changed.
