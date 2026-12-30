# Adapter skills: one small skill per repo

Many repos already contain a skill set for other agents — for example the same skills duplicated under `.agents/`, `.claude/`, `.codex/`, `.cursor/`, `.grok/`. Do **not** create another duplicated copy for Muse. Copies drift.

Instead, create **one adapter skill** in Muse's own workspace (`~/workspace/custom-skills/<repo_snake_case>/`) that:

1. **Points at the canonical source** in the repo (pick one, e.g. `.agents/AGENTS.md` and `.agents/skills/`) and says: read these fresh, follow redirects to coordinator/worker skills.
2. **Scopes the context**: read the repo's `REPO.md`, keep notes/runs in the repo's folder, do not blend detail into global memory or other repos.
3. **Translates tool names** between the repo's conventions and Muse's tools, for example:
   - `search_web` → Muse's web search (finance vertical for market data, where it fits)
   - `run_command` → shell in Muse's workspace (never on your own computer via a paired device)
   - `invoke_subagent` / `spawn_subagent` → Muse subagents, one fresh child per unit of work
   - file reads/writes → Muse file tools in the clone, or the GitHub connector when there is no clone
4. **Records guardrails** that must survive every run: do not trim curated lists, verify data from live sources and mark unverified items, keep independent steps independent, save outputs to the repo's specified paths, ask before committing/pushing unless explicitly asked.
5. **States limits**: what Muse must not do with the output (for example, research output is not personalised advice; do not place trades/orders/payments).

A fill-in template is in [templates/adapter-skill/](../templates/adapter-skill/).

## Naming

Use the repo name in snake_case (`my-repo` → `my_repo`) so the skill activates only for that repo. Keep `include_in_prompt: false` if your skill format supports it, so it does not load for unrelated work.

## Testing an adapter

Do not trust a long workflow on day one:

1. Run **one** named skill from the repo, end to end.
2. Compare its output with the same skill run in your other agent: sources, timestamps, saved paths, table columns, depth — not just conclusions.
3. Record fixes in the adapter skill or the repo's `REPO.md` notes, scoped to that repo only.
4. Then scale up (for example, a pilot batch, review, then the full run).

## Keeping it current

When the repo's skills change, update the adapter only where the mapping or workflow changed. The skill content itself stays in the repo.
