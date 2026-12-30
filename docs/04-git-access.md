# Git access: connector first, deploy key for real work

There are two routes for Muse to work with a GitHub repo. They complement each other.
This page is a step-by-step walkthrough of both, plus creating a brand-new repo —
including the one step Muse cannot do for you.

## Route 1: GitHub connector (API)

Connect GitHub in Muse and select which repositories it may access. This gives file-by-file API access: search repos, read files, issues and pull requests, and approved writes.

Good for: exploring, reading, small edits, checking status across many repos.

Limits: no `.git` checkout, no local history, no running the repo's scripts/tests, awkward for large multi-file outputs. It also **cannot create a new repository** in your account (see "Creating a new repo" below).

### Step by step: connect and verify

1. Ask Muse: *"Connect GitHub first."* Muse shows you a connect link/card.
2. Open it, sign in to GitHub if asked, and choose which repositories Muse may access. You can start with selected repositories and widen later; private repos need to be included explicitly if you want Muse to see them.
3. Back in chat, ask Muse to verify, not just assume: *"Verify you can search my repositories, including private ones, and read a file from a private repo."*
4. Muse should report the account it connected as, how many repos it can see, and a file it successfully read. If private repos are missing, the usual cause is step 2 — re-open the connection settings and add them.

## Route 2: Deploy key + real clone

For a repo Muse actively works in, give it a real checkout. A deploy key is an SSH key that grants access to **one repository only** — not your account, not other repos — and you can revoke it at any time by deleting it. That least-privilege property is the point.

### Step by step: add a deploy key for an existing repo

You need: the repo on GitHub, and admin access to its settings. Total time: about two minutes, most of it waiting for Muse to clone.

1. **Ask Muse to generate the key.** Say: *"For you to be able to git clone, pull and push `<owner>/<repo>`, what should I do? Generate a dedicated deploy key for this repo only and walk me through adding it with write access."*
   - Muse generates a dedicated SSH key pair on its own computer, for this one repo. One key per repo: GitHub does not allow reusing a deploy key across repos.
   - Muse shows you the **public** key (a long line starting `ssh-ed25519 AAAA…`) and its fingerprint. The public key is safe to share. The private key never leaves Muse's computer — never paste private keys, passwords, or tokens into chat, and Muse should never ask you to.
2. **Add the key on GitHub.** Open the repo in your browser, then:
   - **Settings** (top tab of the repo; you need admin access to see it)
   - **Deploy keys** (left sidebar, under "Security")
   - **Add deploy key** (top right)
   - **Title:** something recognisable, e.g. `Muse`
   - **Key:** paste the whole public-key line Muse gave you, exactly as shown, no extra spaces or line breaks
   - **Tick "Allow write access"** if Muse should commit and push. Without the tick, Muse can clone and pull but every push will be refused. This is the step people most often miss.
   - **Add key** (GitHub may ask for your password or 2FA to confirm)
3. **Tell Muse it is added.** Just say *"Added, with write access."* Muse then tests authentication against GitHub, clones into `workspace/repos/<repo>/clone/`, and verifies branch, latest commit and clean working tree against GitHub, reporting them so you can check.
4. **Confirm the execution-risk prompt, once.** Working in a fresh clone can run code (git hooks, filters, repo scripts), so Muse may flag the cloned content and ask for your explicit go-ahead before running git commands or scripts inside it. That is a precaution, not an accusation. If it is your repo and you want Muse working in it, say *"Yes, go ahead and work in the clone"* and have Muse record that decision in the repo's `REPO.md` so you are not asked every time.
5. **Revoke any time.** Repo → Settings → Deploy keys → delete the key. Muse loses access to that repo immediately; nothing else is affected.

### If direct SSH is blocked

Some sandboxed workspaces block outbound SSH (port 22), so the clone in step 3 fails even though the key is correct. The workaround that worked for me: SSH over port 443 via GitHub's `ssh.github.com` endpoint, tunnelled through the workspace HTTPS proxy with a small `ProxyCommand` helper, and a host alias in `~/.ssh/config` per repo. You do not need to build this yourself — ask Muse to set it up and to store `known_hosts` in its persistent workspace so pulls/pushes survive restarts. Record the exact command in the repo's `REPO.md`, for example:

```bash
GIT_SSH_COMMAND='ssh -F /home/<user>/.ssh/config' git pull
```

## Creating a new repo

Muse can write the files, but it **cannot create the repository itself**: the GitHub App behind the connector does not have permission to create repos in your account (GitHub returns `403 Resource not accessible by integration`). This is a two-minute job for you, then Muse does the rest.

### Step by step: new repo, Muse pushes the content

1. **Agree the name and visibility with Muse first**, and let Muse draft the content and show it to you (a zip attached in chat) before anything is public. Decide public vs. private now — changing later is possible but links and clones break.
2. **Create the empty repo on GitHub.** Go to [github.com/new](https://github.com/new) (or the **+** menu → **New repository**), then:
   - **Repository name:** exactly the name you agreed
   - **Public / Private:** as agreed
   - **Leave "Add a README file", ".gitignore" and "license" unticked.** An empty repo is what Muse expects; initialised files can conflict with its first push. (If you do tick README, tell Muse — it can work around it, it just needs to know.)
   - **Create repository**
3. **Tell Muse it exists:** *"Created, public, named `<repo>`."* Muse verifies the repo exists, is empty, and notes the default branch.
4. **Muse pushes the content** through the GitHub connector (approved write), then reads it back to verify and reports the commit hash and the repo URL.
5. **Optional but recommended:** afterwards, ask Muse to replace its local copy with a real clone and register the repo in the per-repo structure (folder, `REPO.md`, adapter skill — see [docs/02-repo-separation.md](02-repo-separation.md)). For a public repo an HTTPS clone is enough to read; add a deploy key (Route 2 above) only if you want Muse pushing via git rather than the connector.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Muse cannot see a private repo | Repo not selected when connecting GitHub | Re-open connection settings, add the repo, ask Muse to re-verify |
| `Permission denied (publickey)` on clone | Key not added yet, pasted incompletely, or added to the wrong repo | Re-paste the full public-key line into that repo's Settings → Deploy keys |
| Clone/pull works, push refused | "Allow write access" was not ticked | Delete the deploy key and re-add it with the tick (GitHub cannot edit it in place); Muse keeps the same key pair |
| Clone hangs or times out despite correct key | Outbound SSH (port 22) blocked in Muse's workspace | Ask Muse for the SSH-over-443 setup above |
| Muse says it cannot create the repo | Expected: the connector's GitHub App lacks that permission | Create the empty repo yourself (steps above), Muse pushes into it |
| First push conflicts with a README | Repo was initialised with a README | Tell Muse; it will reconcile rather than overwrite blindly |

## Commit and push agreements

- **Pull before every run, not just before pushing.** If other agents or devices also work on the repo, `origin/main` moves between your sessions — scheduled runs from another agent can land overnight. Before running any skill or workflow in the clone: check the tree is clean, fetch, fast-forward pull. If the tree is dirty, branches have diverged, or a pull would conflict, Muse stops and reports instead of merging, rebasing, stashing or overwriting others' work. Record this in the repo's adapter skill so it applies to every run, including ones queued from a launcher Space.
- Muse asks before committing/pushing unless you explicitly asked in that request.
- Before pushing: fetch first; if origin moved, fast-forward or stop and report conflicts — never overwrite others' work.
- Stage only the paths belonging to the task; check `git status` for unrelated changes and exclude them.
- Verify after pushing: remote head matches the new commit, working tree clean. Report the commit hash.
- Commit authorship: Muse's commits should carry a Muse identity, not yours, so history shows who actually did the work.
