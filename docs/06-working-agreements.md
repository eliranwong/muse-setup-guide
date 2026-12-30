# Working agreements

The habits that made the first days go well. State them explicitly; Muse remembers and applies them.

## Approvals

Muse asks first before:

- speaking for you to other people (messages, email, calls),
- signing you up for something,
- spending your money,
- deleting or cancelling your things,
- committing or pushing to a repo (unless you explicitly asked in that request).

Everything else — reading, searching, organising its own workspace, drafting, preparing options — it should just do, then tell you what it did.

## Files: always hand them over

A file saved on Muse's computer has not reached you. Agree that when Muse produces reports or documents, it attaches them in chat (a zip for a set, plus key files individually) in the same message that says they are ready — not just a path you cannot open.

You can also browse Muse's files in the app's Library / System Files, upload files there or attach them in chat (zip a whole folder first), and ask Muse to move, download, or organise files for you. There is no direct SSH/terminal login to Muse's computer; Muse is the operator.

## Verification over confidence

- Prices, dates, metrics and other facts that change must be checked from fresh sources during the run, never filled from memory. Unverified items are marked unverified.
- Before reporting a task complete, Muse checks the result: file exists, line counts, commit hash matches remote, working tree clean.
- If something failed or was skipped, it says so plainly, with the reason — no silent trimming of a workflow you specified.

## Long workflows

For multi-step repo workflows (dozens of scanners, audits, migrations):

1. **Pilot first.** Run one unit, review quality against your other agent's output, then scale.
2. **One fresh subagent per unit** keeps steps independent and avoids context bleed; small parallel batches are a reasonable speed/quality trade-off if you accept the deviation explicitly.
3. **Quality gates per unit** (candidate counts, required sections, sourcing) before moving on; re-run thin results with specific gaps named.
4. **Stop points you control:** "run #00–#09, then stop for my review" beats an unattended full run on day one.
5. **Finish the whole workflow**, including post-steps (synthesis, deep-dives, risk/quality reports, logs, README) and the commit/push you authorised — or report exactly where it stopped.

## Corrections

When Muse gets something wrong, correct the specific thing and ask it to record the fix where it belongs: adapter skill or `REPO.md` for repo matters, global memory for personal preferences, operating conventions for workspace habits. Scoped corrections stay scoped.
