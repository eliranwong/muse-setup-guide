# Repo Dashboard

Build a consistent repo-based dashboard Space for any of the user's git repositories.
Generalised from a first working repo dashboard after several live failures.
Per-repo separation still applies: one folder ~/workspace/repos/<repo>/, one adapter
skill, one dashboard Space per repo; never blend repo context.

## When to use
The user adds a repo and wants the dashboard, or asks to replicate/fix the pattern.

## Prerequisites
- Repo registered in ~/workspace/repos/README.md with REPO.md identity card.
- Clone in ~/workspace/repos/<repo>/clone/ (deploy key write if runs push; else HTTPS).
- Adapter skill ~/workspace/custom-skills/<repo_snake_case>/ with repo rules.
- Confirm repo scope with the user before acting.

## Dashboard components (all, unless repo has no skills/workflows)
1. Results home: latest outputs per result kind, headline status, links. Repo is
   source of truth; dashboard is a view. Label research/not-advice where relevant.
2. Live tab: progressive run checklist pending/running/done/failed, headline per
   step, partial labelling, Read report opens in-Space reader.
3. Skills launcher (if repo has skills): catalog generated from canonical skills
   folder front matter, deduplicated wrapper/worker, grouped, search prominent,
   favourites pinned, most-used first. Push defaults Yes, No per run.
4. Repo tab: whole tree, collapsible folders + counts, path search, recent-run
   shortcuts, local-change badges + filter, ahead/behind, last-refreshed + HEAD.
5. Refresh button (Repo + Results): triggers pull (clean check, fetch, ff-only,
   stop+report dirty/diverged), refresh tree/catalog/results, report what changed.
6. Requests tab: run request states pending/acknowledged/done/cancelled.

## Hard-won rules (do not relearn)
- Event-driven start: creating a request triggers Muse immediately; entry is the
  instruction, no approval round-trip. Hourly safety-net poll for missed triggers.
  Polling as primary is too slow for time-sensitive work and burns daily run budget.
- Spawned run agent CANNOT message main chat. Brief wording cannot deliver files.
  Delivery routes: (a) in-Space reader with synced contents, (b) 10-min watcher cron
  attaching new files + resuming stalls >20min, (c) GitHub links secondary.
- Progressive = files, not headlines. Batch commit/push + syncLocalFiles +
  setFileStates after each batch BEFORE marking step DONE. DONE = readable in-Space.
- Local-first reading: unpushed/modified/untracked/awaiting-review files readable
  in-Space with state badges; GitHub link secondary. Seed latest outputs at build.
- File transport may base64-encode content: server must decode canonical
  base64-to-UTF8 on sync and repair legacy rows; verify by opening a real file.
- Run panel opens inline under the tapped row (or scrolls into view), never only at list top — deep-list taps must not look dead. Star toggles favourite only, panel stays open.
- Reader state must survive host remount (tab/open file/tree state persisted);
  poll until content lands; 60s honest timeout + retry + GitHub fallback.
- Pull before every run and before push; stop+report divergence, never merge over
  other agents. Muse commit authorship. Stage only run paths.
- Push flag in request governs commit/push; push off = stop before commit, ask.
- Verify with a real run the user needs, watching chat + dashboard, not build audit.
  Test: autostart fires, batch files readable mid-run, stall recovery, refresh pull,
  unpushed file readable, README renders as Markdown not base64.
- Measure usage % before/after big runs if the user asks cost; exact tokens unavailable.

## Build sequence
1. Generate catalog JSON + tree (git ls-files) + latest-results seed from clone.
2. artifact.create_web_fullstack, send_input with this spec + repo specifics
   (result kinds, skill groups, canonical folder, output paths).
3. Seed latest outputs' contents at build (builder reads clone).
4. Safety-net cron hourly + delivery/stall watcher 10m (watch daily run budget;
   one watcher can serve all repos — extend its scan list, do not duplicate).
5. Record Space slug in repo REPO.md + registry; ask guide-update question.
