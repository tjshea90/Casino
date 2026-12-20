# Handoff entry point (branch `main`)

The real handoff is `HANDOFF.md` on the work branch `ccr-4739e32a-lc758b` (LIVE STATUS block at the top). This page
only tells a new session where to go.

- **Done:** Neon Reaper 3.0.0 "DREAD" finished and published as GitHub Release build-7 (commit `952df3b`, 2026-11-09).
  Dragon's Hoard unchanged since 1.1.0. Both games at 94 % RTP.
- **Separate one-off build (not on any branch):** "Neon Reaper Last Spin" v1.0.0 was built on 2026-11-11 on
  `claude/neon-reaper-single-use-apk-ejyyok`. That branch was force-reset to the first commit at 23:06 UTC the same day,
  so its work is on no branch now; its last commit is `59cd735`. Ask Tj before bringing it back.
- **In progress:** nothing. The work queue is empty; start new work only when Tj asks.
- **Exact next step:** none queued. Optional follow-ups are listed in the work branch's `HANDOFF.md`.
- **Files touched last:** on the work branch, `CLAUDE.md` (handoff rule, 2026-12-20). On `main`, this file and `CLAUDE.md`.
- **How to resume:** `git fetch origin ccr-4739e32a-lc758b && git checkout ccr-4739e32a-lc758b`, read its `CLAUDE.md`
  and `HANDOFF.md`, run `tools/setup_sandbox.sh`, then work on that branch and checkpoint with `tools/checkpoint.sh "msg"`.
