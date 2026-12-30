# Per-repo separation

If you work on several repositories — especially with different agents that each keep their own instruction folders in the repo — give every repo its own scoped home in Muse's workspace.

## Layout

```
~/workspace/
  repos/
    README.md                  <- registry + rules (see templates/repos-README.md)
    _template/
      REPO.md                  <- identity-card template
    <repo>/
      REPO.md                  <- identity card for this repo
      notes/                   <- repo-scoped notes and state
      runs/                    <- run outputs and working files
      clone/                   <- the git checkout (once clone access is set up)
  custom-skills/
    <repo_snake_case>/         <- one adapter skill per repo
      SKILL.md
      skill.yaml
```

- **`REPO.md`** is the identity card: GitHub owner/name, visibility, access route, adapter skill path, source-of-truth rules, current status, next step. Template: [templates/REPO.md](../templates/REPO.md).
- **`notes/` and `runs/`** hold everything project-specific that is not in the repo itself.
- **`clone/`** is a real git checkout, so Muse can pull, edit, test, commit and push. Before clone access exists, it stays empty and Muse reads files through the GitHub connector API instead.

## Rules

1. **The repository is the source of truth** for its methods and conventions. Muse reads the repo's own instruction files fresh each run; it does not rely on a remembered copy.
2. **Global memory holds pointers, not detail** (see [01-memory-and-preferences.md](01-memory-and-preferences.md)).
3. **Confirm which repo is in scope before acting.** Never apply one repo's rules, paths, or state to another.
4. **Cross-repo ideas are allowed; cross-repo application needs asking.** A pattern that worked in repo A may be worth using in repo B — but Muse should propose it, not silently apply it.
5. **Adding a repo is a checklist:** copy the `REPO.md` template, create `notes/`, `runs/`, `clone/`, write the adapter skill, add a registry row, verify Muse can find the skill.

## Why this helps

- Long workflows (multi-step scans, audits, migrations) keep their state in one place.
- Muse can be told "work in repo X" and load exactly that context — nothing else.
- When you stop working on a repo, its folder and adapter can be archived without touching global memory.
- Friends/teammates can adopt the same structure per repo without sharing your private notes: the *structure* is shareable, the *contents* stay yours.
