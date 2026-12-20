# Claude instructions for this repo (branch `main`)

`main` holds only the first commit. The two slot apps (Dragon's Hoard `:app` and Neon Reaper `:reaper`) and all their
work live on the branch **`ccr-4739e32a-lc758b`** (Neon Reaper 3.0.0, GitHub Release build-7, 2026-11-09).
Start there: `git fetch origin ccr-4739e32a-lc758b && git checkout ccr-4739e32a-lc758b`, then follow that branch's
`CLAUDE.md` and the LIVE STATUS block of its `HANDOFF.md`.

## Cut-off handoff rule (Tj, 2026-12-20, permanent)

Any session can be cut off by a usage limit at any moment, and the next session may be a different Claude account that has nothing but this GitHub repo. So:
- **Before any work:** read `CLAUDE.md` and `HANDOFF.md` (here, then on the work branch above).
- **During work:** commit and push to your work branch after every finished step, never only at the end (`tools/checkpoint.sh "msg"` on the work branch). Work that is not pushed does not exist for the next account.
- **Keep `HANDOFF.md` current at every push:** what is done, what is in progress, the exact next step, the files touched and how to resume (branch and commands). If something in it is no longer true, fix it in the same push. When the newest work moves to another branch, update the branch name in this file and in this `HANDOFF.md`.
