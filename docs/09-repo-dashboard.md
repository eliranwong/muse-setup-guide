# Repo dashboard: one pattern for every repository

Once the per-repo structure exists (folder, adapter skill, clone), each repo can get the same dashboard Space, built the same way every time. Ask Muse to save the pattern as a reusable skill for itself first — then adding a repo is applying a checklist, not reinventing a design. A ready-made version is in [templates/skills/repo_dashboard/](../templates/skills/repo_dashboard/SKILL.md): copy it into Muse's custom-skills folder (ask Muse to install it from this repo) and adapt names. The pattern below was generalised from one working repo after several live failures; the failure lessons are the valuable part.

## Components

- **Results home:** latest outputs per result kind, headline status. Repo is source of truth; dashboard is a view.
- **Live tab:** progressive run checklist (pending/running/done), headline per step, partial labelling.
- **Skills launcher** (if the repo has skills): catalog generated from skill front matter, deduplicated, grouped, searchable, favourites pinned; push defaults to Yes, No per run.
- **Repo tab:** whole file tree, collapsible folders with counts, path search, recent-run shortcuts, local-change badges and filter, ahead/behind, last-refreshed time and HEAD.
- **Refresh button:** triggers a git pull (clean check, fetch, fast-forward only; dirty/diverged stops and reports), then refreshes tree, catalog and results, and reports what changed.
- **Requests tab:** run states pending/acknowledged/done/cancelled.

## Rules learned the hard way

- **Event-driven start.** Creating a request triggers Muse immediately; the entry is the instruction, no approval round-trip. Polling as the primary mechanism is too slow for time-sensitive work and burns a daily scheduled-runs budget; keep only a slow safety-net poll for missed triggers, plus a faster watcher that delivers new files and resumes stalled runs.
- **The spawned run agent cannot message your chat.** No brief wording fixes that. Delivery must be designed around it: in-dashboard file reader with synced contents, a watcher attaching files, GitHub links as secondary.
- **Progressive means files, not headlines.** Batch commit/push and content sync after each batch, *before* marking a step done. Done means readable.
- **Local-first reading.** Unpushed, modified, untracked and awaiting-review files must be readable in the dashboard with state badges; GitHub shows only the published subset. Seed the latest outputs at build time.
- **Watch the transport encoding.** File content may arrive base64-encoded; decode on sync, repair stored rows, and verify by opening a real README — gibberish is a bug, not a rendering choice.
- **Run panels open where you tapped.** Inline under the row, scrolled into view — a panel opening only at the list top makes deep-list taps look dead. The favourite star must not close the panel.
- **Reader state must survive remounts.** Tab, open file and tree state persisted; poll until content lands; honest timeout with retry instead of fetching forever.
- **Pull before every run and before push.** Other agents move remote main; stop and report divergence instead of merging over their work. Muse's commits carry a Muse identity.
- **Verify with a real run you need**, watching chat and dashboard together: autostart fires, batch files readable mid-run, stall recovery, refresh pull, unpushed file readable, README renders as Markdown. A passing build audit proves none of that.

## Adding the next repo

1. Register the repo (folder, identity card, adapter skill, clone with deploy key if it pushes).
2. Generate catalog, tree and latest-results seed from the clone.
3. Build the Space from the saved pattern skill, with repo specifics: result kinds, skill groups, canonical folders, output paths.
4. Extend the shared watcher/safety-net to the new repo instead of duplicating schedules.
5. Test with one real run before trusting it.
