# <owner>/<repo>

- **GitHub:** <owner>/<repo> (<public/private>)
- **Adapter skill:** `~/workspace/custom-skills/<repo_snake_case>/`
- **Access route:** GitHub connector (API) / git clone via dedicated deploy key in `clone/` (record the exact git/SSH command if non-standard)
- **Source of truth in repo:** <e.g. `.agents/AGENTS.md` and `.agents/skills/`>
- **Working folder:** `~/workspace/repos/<repo>/`
- **Status:** <current state, dated>
- **Next step:** <what happens next, and whose decision it waits on>

## Repo rules that matter

- <Conventions, commands, and gotchas specific to this repo. Keep the full method in the repo itself; this is the short list.>
- Ask before committing or pushing, unless explicitly asked in the current request.

## Notes

- Repo-scoped notes and run state live in `notes/` and `runs/` beside this file, not in global memory.
