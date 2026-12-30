# Git access: connector first, deploy key for real work

There are two routes for Muse to work with a GitHub repo. They complement each other.

## Route 1: GitHub connector (API)

Connect GitHub in Muse and select which repositories it may access. This gives file-by-file API access: search repos, read files, issues and pull requests, and approved writes.

Good for: exploring, reading, small edits, checking status across many repos.

Limits: no `.git` checkout, no local history, no running the repo's scripts/tests, awkward for large multi-file outputs.

## Route 2: Deploy key + real clone

For a repo Muse actively works in, give it a real checkout:

1. Ask Muse to generate a **dedicated SSH key pair for that one repo** and show you the public key. (One key per repo: GitHub does not allow reusing a deploy key across repos, and least privilege is the point.)
2. In GitHub: repo → **Settings → Deploy keys → Add deploy key**. Title it something recognisable (e.g. "Muse"), paste the public key, and **tick "Allow write access"** if Muse should push. Without that tick it can clone/pull but not push.
3. Tell Muse it is added. Muse tests authentication, clones into `workspace/repos/<repo>/clone/`, and verifies branch, latest commit and clean working tree against GitHub.
4. You can revoke access at any time by deleting the deploy key. It grants access to that repo only — not your account, not other repos.

Never paste private keys, passwords, or tokens into chat. The public key is safe to share; the private key never leaves Muse's computer.

### If direct SSH is blocked

Some sandboxed workspaces block outbound SSH (port 22). The workaround that worked for me: SSH over port 443 via GitHub's `ssh.github.com` endpoint, tunnelled through the workspace HTTPS proxy with a small `ProxyCommand` helper, and a host alias in `~/.ssh/config` per repo. Ask Muse to set this up and to store `known_hosts` in its persistent workspace so pulls/pushes survive restarts. Record the exact command in the repo's `REPO.md`, for example:

```bash
GIT_SSH_COMMAND='ssh -F /home/<user>/.ssh/config' git pull
```

### Execution-risk checks

Working in a fresh clone can run code (git hooks, filters, repo scripts). Muse may flag cloned content and ask for your explicit go-ahead before running git commands or scripts inside it. That is a precaution, not an accusation — confirm once, per repo, and have Muse record your decision in `REPO.md`.

## Commit and push agreements

- Muse asks before committing/pushing unless you explicitly asked in that request.
- Before pushing: fetch first; if origin moved, fast-forward or stop and report conflicts — never overwrite others' work.
- Stage only the paths belonging to the task; check `git status` for unrelated changes and exclude them.
- Verify after pushing: remote head matches the new commit, working tree clean. Report the commit hash.
