# Per-repo structure

I prefer repo-based skills so memory for different kinds of work does not mix. This folder is the registry and home for repo-scoped work in Muse's workspace.

## Layout

Each repository gets one folder here, named after the repository:

- `repos/<repo>/REPO.md` — identity card: GitHub owner/name, visibility, access route, adapter skill, source-of-truth rules, current status, next step.
- `repos/<repo>/notes/` — repo-scoped notes and state. Project detail lives here or in the repo itself, not in global memory.
- `repos/<repo>/runs/` — run outputs and working files for that repo.
- `repos/<repo>/clone/` — the git checkout, once a clone route (deploy key) is set up. Empty until then; the GitHub connector route reads files via the API instead.

Each repository also gets one adapter skill at `~/workspace/custom-skills/<repo_snake_case>/` (`SKILL.md` + `skill.yaml`), scoped by name and description so it only activates for that repo.

## Rules

- The repository itself (its `AGENTS.md`, skill folders, docs) is the source of truth for methods and conventions. Read it fresh each run; do not rely on a remembered copy.
- Global memory (`~/MEMORY.md`) holds only pointers and preferences about a repo, never its internal detail.
- Before acting, confirm which repo is in scope. Never apply one repo's rules, paths, or state to another.
- Cross-repo ideas are allowed, but ask before applying a pattern from one repo to another.
- Add a new repo by copying `_template/REPO.md`, creating its folders, writing its adapter skill, and adding a row to the registry below.

## Registry

| Repo | Adapter skill | Access route | Status |
|---|---|---|---|
| `<owner>/<repo>` | `<repo_snake_case>` | GitHub connector / git clone via deploy key | `<status, dated>` |
