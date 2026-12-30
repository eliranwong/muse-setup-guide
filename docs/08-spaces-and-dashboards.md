# Spaces and dashboards: where the work lives

Chat is where you instruct Muse. It is a poor place to *keep* things: transcripts scroll away, and nobody wants to search a conversation for a renewal date. Muse's answer is **Spaces** — web pages or apps Muse builds for you inside Muse, living in your Library and sidebar, opening on phone and web, persisting between conversations.

## What a Space is

- **Static Space:** a page whose content is fixed when built — a report, a guide, a one-off dashboard snapshot. Displays data; saves nothing a visitor enters.
- **Fullstack Space:** a real little app with its own stored data and actions. You can add, edit and complete records in it directly, and Muse can read and update the same data. Choose this for anything ongoing: trackers, lists, dashboards.
- A Space can also have a **home-screen widget** view when its value reads at a glance (a count, a status, a short list), and scheduled refreshes when its content goes stale.
- Spaces can be **shared** with people you are connected to in Muse, with view/use/edit levels; a shared Space can be kept current by both people's Muses. That is the shareable-page route that needs no server, tunnel or domain of your own.

## A dashboard is a Space with a job

"Dashboard" is not a separate feature. It is what a Space becomes when it visualises the current state of something and stays current. Two patterns from my setup:

### Personal-area dashboard

Built on top of the [personal area](07-personal-area.md):

- An **Upcoming** summary at the top: overdue items and anything due in the next seven days, sorted by due date. The same count appears on the home-screen widget.
- The six domains (health, finance, home, family, admin, notes) as sections, each with open/done counts.
- Items carry title, domain, optional due date and note, and status; add/edit/complete/reopen/delete in the Space, or just tell Muse in chat ("car insurance renews 15 March") and Muse files it in the right domain.
- It starts **empty**. Muse should never seed a personal dashboard with invented appointments, amounts or names — test data belongs in testing, clearly marked, and must be gone before handover.
- A standing reminder in the UI: no account numbers, government IDs or passwords. The dashboard records *that* something renews and when, never the credentials around it.

### Scan/results dashboard (pattern)

The same shape works for repo workflows: latest run's headline results, regime/status, history across runs, links to full reports. Muse reads the repo (the source of truth stays there) and the Space is only a view. If the view and the repo ever disagree, the repo wins and the Space gets refreshed.

## Rules that keep Spaces useful

- **One source of truth, named.** If a Space and a folder/repo both hold the same information, decide which is canonical and say so. Two silently diverging copies are worse than one imperfect one. In my setup the personal folders are the record and the dashboard is the working view Muse keeps in sync; the repo is canonical for scan results.
- **Empty is honest.** A new dashboard with no data should look inviting, not fake. Invented sample data in a personal tool destroys trust in every real number next to it.
- **Glanceable first.** The top of the dashboard answers "what needs me?" in five seconds: overdue, due soon, changed since last look. Detail lives below or one tap deeper.
- **Capture stays effortless.** Adding an item must be possible both in the Space and by telling Muse in chat or voice. If capture requires opening a form, items will not get captured.
- **Refresh on a schedule only where content goes stale.** A personal dashboard changes when you or Muse change it; a market/results dashboard may want a daily refresh. Unnecessary refreshes are noise and cost.
- **Share deliberately.** A Space shared with a connection exposes whatever is in it. Personal dashboards stay unshared; shared Spaces get their own, purpose-built content.

## How to ask for one

> Build me a personal-area dashboard Space: my six personal domains (health, finance, home, family, admin, notes), an Upcoming summary of overdue and due-within-7-days items, add/edit/complete/delete for items with title, domain, optional due date and note, starting empty with no invented data, and a home-screen widget view of the upcoming count.

Then test it like any other workflow: add a real item, complete it, check the widget, and only then rely on it. If the shape is wrong, say what to change — Spaces are cheap to revise, and saved versions mean an earlier version can be restored.

## Skill launcher: replacing slash autocomplete

IDEs and terminal agents often autocomplete repo-local skills when you type `/`. Muse chat has no equivalent for a repository's skill library — and with a hundred-plus skills, remembering exact names is real friction. The workaround that works well: a **launcher Space** per repo, combined with that repo's results dashboard.

- **Catalog generated, not hand-written.** Muse reads each skill's front matter (`name`, `description`) from the canonical skills folder, deduplicates wrapper/worker pairs, and seeds the Space. In my case 173 entries became 110 skills. New skills appear when Muse refreshes the catalog; nothing is invented.
- **Search is the autocomplete.** A prominent search box filtering name + description, skills grouped (workflows, scanners, ticker tools, predictors, other), favourites pinned (the most-used workflow first), recent/use counts.
- **Tap → parameters → run request.** Only the parameters that skill needs (ticker, scope, push yes/no). The Space stores a structured request (pending/acknowledged/done/cancelled) and shows a copy-ready chat prompt as a fallback.
- **Event-driven start, not polling.** The first version polled the queue every 15 minutes and asked for approval before starting. For time-sensitive work (trading analysis) that delay defeats the purpose: the market described no longer exists. Final design: creating a request in the Space triggers Muse immediately, and your launcher entry *is* the instruction — no approval round-trip. Push follows the flag you set in the request; if push is off, Muse stops before committing and asks. A slow scheduled poll (hourly) remains only as a safety net for a missed trigger. Note scheduled checks have a daily budget, so fast polling is not a free substitute for a real trigger.
- **Progressive results for meta-skills.** Workflows that run many sub-skills (e.g. 50 scanners, 12 sector scans) should publish as they go: a Live view in the Space (pending → running → done checklist, headline per finished step, partial labelling), incremental commit/push per batch, and milestone messages in chat. Early context reports (regime/macro) go first — they often answer "act today or not" minutes into the run.
- **Results home in the same Space.** Latest run per result kind, headline status, top results, risk summary — parsed from the repo after each run, repo remaining the source of truth. Plan the kinds first if a repo produces many different result types; do not force them into one table.

Honest limits: it is one tap further away than `/` in the input box. In exchange you get descriptions, grouping, favourites and history that a slash menu never shows — and it works from your phone.

### Lesson: progressive means files, not headlines

First live test failure: the run streamed status to the Live tab, finished and pushed — but the user never received the actual report files as they completed, only headlines. Root cause: the brief given to the spawned run agent required Live-tab updates and mentioned attaching files once, at the end. Fixes that generalise:

- In the spawn brief, make file delivery **mandatory and explicit per batch**: attach the actual completed report files in chat as each step/batch lands; Live/status updates do not count as delivery.
- A request cannot be marked done until the final message attaches the integration report plus a zip of the run folder.
- Test the whole loop with a real run you actually need, and watch the *chat*, not just the dashboard. A green progress bar is not proof the user can read anything.
