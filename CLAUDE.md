# Claude instructions for this repo

**Before any work: read every standing rule in this file first** ("Standing rules for all work" below and all the others; Tj, 2026-12-26).

- **Always read the "LIVE STATUS" block at the top of `HANDOFF.md` first** — it is the resume point and work queue.
- **Branch:** work on the branch your session was assigned (`git branch --show-current`); never push elsewhere without the
  user's OK. Older sessions used `claude/slot-machine-app-3z9h9s`; the 94 %-RTP task uses `ccr-5cf48990-4m3710`.
- **Checkpoint constantly** (sessions get cut off): `tools/checkpoint.sh "msg"` after every meaningful step, and keep the
  HANDOFF LIVE STATUS block true. Details of the checkpoint ladder are in HANDOFF.md.

## Cut-off handoff rule (Tj, 2026-12-20, permanent)

Any session can be cut off by a usage limit at any moment, and the next session may be a different Claude account that has nothing but this GitHub repo. So:
- **Before any work:** read `CLAUDE.md` and `HANDOFF.md` (its LIVE STATUS block first).
- **During work:** commit and push to your work branch after every finished step, never only at the end: `tools/checkpoint.sh "msg"`. `main` holds only a pointer to this branch; the newest work branch is `ccr-4739e32a-lc758b`. Work that is not pushed does not exist for the next account.
- **Keep `HANDOFF.md` current at every push:** its LIVE STATUS block must always say what is done, what is in progress, the exact next step, the files touched and how to resume (branch and commands). If something in it is no longer true, fix it in the same push.

## Audit and improvement rule (Tj, 2026-12-21, permanent)

Added on top of the standing rules in this file; it changes and removes none of them. In Tj's words:

> If I ask claude to audit or look for improvements in apps, do not make up improvements if there are none or if they are likely to cause regressions. It is a legitimate response for claude to respond that it could not find updates or changes worth building into the app. Updates and changes must be legitimate and worth building, and unlikely to cause regressions or problems or slow down the app or waste battery.

## Standing rules for all work (Tj, 2026-12-26, permanent)

Added on top of every other rule in this file; it changes and removes none of them. Where another rule here is stricter (a limit on subagents or on releases, for example), that one stands.
**Every session, on any account, reads all the standing rules by itself before any work starts: this section, the cut-off handoff rule, the audit and improvement rule and the rest of this file.** Tj should never have to ask for it. Copy them into the brief of every worker, thread and subagent. Rules 1 to 3 are in Tj's words:

**1. Tools, skills and plugins**

> for any app changes or builds or updates, claude may use any tool, skill, or plugin which can help claude complete the task in any way, such as by improving build quality, speed, efficient claude usage, gui improvements, android coding knowledge and efficiency, or anything else that can improve claude's ability to complete the task and any part of the task. For this, claude may review all current plugins and skills, and also request or make a card for additional plugins and skills not already connected which I can approve. If claude can automatically use plugins and skills without my approval, do so.

**2. A saving system before any work, and frequent checkpoints**

> ALWAYS, for any medium or large task, frequently save progress and data and checkpoint. Claude may save progress, data, checkpoints, and handoffs to the github repo and/or the vps. Always assume that claude usage can run out at any time and interrupt claude in the middle of any task. A fresh claude account and session with zero context should be able to pick up and continue what claude was working on when it was interrupted by usage limits. Ensure that claude sets up and uses a frequent checkpoint, data and progress and note saving system BEFORE beginning any work. Ensure that claude is made aware that it can be stopped abruptly by usage limits at any time and it must frequently save notes, findings, data, and checkpoint all progress for future claude accounts and sessions to resume work without loss of progress or data. This includes, but is not limited to, all findings and reports and research and emulator logs and findings, notes, code changes, code changes in progress, checkpoints, what is done and what needs to be done, etc.

**3. No harm before any release**

> For all future prompts in which I ask for any changes, updates, builds, reviews which result in new builds, our anything else resulting in a new app build and release for any of my apps, before the update is released, ensure that any changes, updates, or new features in the app do not cause regression, slow down the app or any features unnecessarily, break or slow down any features in the app, cause the app to use more battery cpu or ram than necessary (look for battery leaks and races), or otherwise negatively affect the app in any way. Updates to my apps should be positive only and never negatively affect the app. It is claude's discretion whether to thoroughly test the full app comprehensively to satisfy this requirement (such as after any major or important updates which could affect multiple parts of the app), or a small-scale quick test (light testing or targeted testing after small app changes unlikely to cause problems). Make sure that claude automatically sees this standing rule and the other standing rules on every session immediately before any work is started on any project. Make sure claude abides these standing rules and the prior standing rules set before starting any code session or build or change to any of my projects, apps, or github repos. Claude should read all of the rules automatically without any input from me.

**4. Models and effort** (Tj, 2026-12-19, the model updated 2026-12-21): "claude code workers should be deployed at Opus 5.6 at Their maximum Effort level. Agents and subagents should be opus 5.6 max". This holds wherever a model or an effort can be chosen; a session that can't choose its own carries on with the one it has. The best code quality comes before time and usage.

**5. Big Java jobs** (Tj, 2026-12-20): for a large job in Java code (many files, or a big round of changes), install the Java language server (jdtls) at the start of the session, so that the jdtls-lsp plugin catches errors while editing. Small jobs skip it, because the GitHub Actions build still catches compile errors.

**6. Review findings** (Tj, 2026-12-12): "Do not assume correctness". Check every finding in the code before you fix it.

**A new repository** gets all of these rules in its `CLAUDE.md`, and a `HANDOFF.md`, with its first commit.

## Other rules
- Keep the APK small and fast (Android 10 Go / MT8168): framework APIs only, no AndroidX.
- Never change pay tables / reel strips without re-running the RTP tests. Both games target **94.00 % RTP**:
  Dragon's Hoard `RtpTest` (exact, ±0.02 %) and Neon Reaper `RtpExactTest` + `CalibrationTest` + `FullGameTest`
  (94 % at every stake). Python references: `tools/dragon_model.py`, `tools/reaper_model.py`.
- **Release check first, every time (Tj, 2026-12-26; rule 3 of "Standing rules for all work" in `CLAUDE.md`):** before shipping, compare with the last released version. Nothing that worked may be broken, slower or gone, and no more battery, CPU or RAM than needed (look for battery leaks and races). Write what was tested, and what was not, into the handoff.
- To ship: copy release APKs into `release/` and bump versionName/versionCode, then `SHIP=1 tools/checkpoint.sh "release vX"`.
  **Pushing `release/*.apk` on any branch publishes a public GitHub Release** (release.yml) — do it deliberately.
- **Release trap (happened once):** `release.yml` fires on any push whose diff against the branch's PREVIOUS remote tip touches
  `release/*.apk` — including the first push after merging another branch that already contains the APKs. That published a
  stray "Casino build 5" (unchanged APKs). Before a first push of a branch, check `git diff --stat origin/<branch>..HEAD -- release/`.
- **Math changes are not done until adversarially checked:** an independent audit found a staking exploit (101–104 % RTP) that
  the author's own tests missed. When touching bonus/relic/stake logic run `python3 tools/reaper_model.py exploit` and
  `NoExploitTest`, and have a separate agent try to beat the house with adaptive policies.

