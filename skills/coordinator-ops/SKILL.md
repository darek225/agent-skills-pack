# Coordinator Ops

## Purpose
Make delegated multi-agent builds trustworthy: the coordinator's contract, how to verify its work independently, how to recover from dead workers, how to detect stalls cheaply, and how to pause without blinding the watcher.

## Workflow

### 1. Dispatch with a contract, not just a task
Every coordinator gets, in its prompt:
- **Worktree + branch**: fresh `git worktree`, branch off current `origin/main`. Never build on the main tree.
- **Lock file**: path + exact JSON schema. Coordinator writes `{"status":"building","started_at","heartbeat","phase","last_commit_sha",...}` and refreshes the heartbeat **every ≤15 min AND on every commit, push, and gate run**.
- **Terminal states only**: `awaiting-merge` (with `gate_summary` incl. exact counts) or `failed` (with `failure_reason`). Never left `building`. An empty final report = failure.
- **Never merge to main itself.** It pushes the branch and reports; the parent merges.
- **Honest-skip rule**: if the work turns out already done or non-viable, no padding commits — report why and name the next slice.

### 2. Verify independently before merging
Never merge on the coordinator's report alone:
1. `git fetch origin`, rebase the branch onto current `origin/main` (expect zero conflicts for isolated tracks; resolve carefully otherwise).
2. Re-run the gates yourself on the rebased tree: typecheck, the relevant test/verify suites, the build. Read exact counts; compare against the coordinator's claims.
3. Only then `git merge --no-ff` into the main tree and push.

### 3. Recover, don't restart
- **Dead worker, committed work survives**: check `git log`/staged changes in the worktree before re-dispatching — a dead worker's commits are often intact and verifiable.
- **Daemon restarts kill workers silently**: the heartbeat going stale (>30 min while `building`) is the signal. Re-dispatch a recovery coordinator pointed at the existing worktree/branch, not a fresh one.
- **Worktree HEAD unchanged 90+ min while `building`** = alive but stuck: inspect, then redirect or replace.

### 4. Watch cheaply, wake rarely
Deterministic condition → hook/poll script (zero-LLM), not an agent cron:
- Poll script under a hooks dir, state under a state dir, ends in exactly one `silent`/`wake`.
- Wake only on: stale heartbeat (>30 min building), `awaiting-merge` older than 2h, missing worktree, missing lock, or plan exhausted.
- `dry_run` until the script is correct, then `enable`. New hooks start disabled.

### 5. Distrust "impossible"
When a coordinator reports something can't be done (no restart path, tool unavailable, blocked):
1. Check it yourself with direct tools before accepting — coordinators satisfice.
2. Prefer building a stand-in over waiting (e.g. install the missing service locally) when the wait has no ETA.
3. Record the actual constraint found (with the commands run) so the next session doesn't re-learn it.

### 6. Pause with an expiry date, never silently
- Write every pause into the loop contract with three fields before stopping work: the reason for the pause, the date the pause was set, and a review date no later than 7 days after the pause was set unless the user names a later date.
- Never write a bare paused or stopped status with no reason and no review date, because a watcher that honors the pause will then stay silent for as long as the pause lasts.
- Make the watchdog wake on pause expiry even when the contract still says paused, and list the queued work in that wake, including any branch tip ahead of main and any unmerged slice.
- Treat pause expiry as a decision point only: resume, extend with a new review date, or retire the loop at that wake, instead of resuming work automatically.
- Check the paused contract itself when a loop looks idle, and do not trust a silent watchdog as proof that nothing is waiting, since a paused flag silences the same watcher that would otherwise report the stall.

## Log progress incrementally, not only at the end
- Write each completed work item into the progress log as its own row the moment it finishes, with its check result, instead of holding results for one final report.
- Refresh the heartbeat and the progress log together, and treat 60 minutes with no commit, no new progress row and no gate result as progress-stale even when the heartbeat is still fresh.
- Report progress to the parent at every contract checkpoint without waiting to be asked, and name the current item, the last completed row and the next item in that report.
- Stop a marathon session that has produced no logged row and re-dispatch it as smaller items with a row each, instead of letting one long unlogged session hold the lane.
- Wake the watchdog on progress-stale as well as heartbeat-stale, and list the last logged row and the time since the last commit in the wake.

## Split work by the scarce resource it actually needs
- Classify every item before dispatch by the scarce resource it needs, such as a single live app session, the user's machine, a browser session, or only the local machine.
- Run items that need no scarce session in parallel lanes, and queue only the verification step that truly needs the session behind the session holder.
- Never serialize a whole build, model or preparation pass behind a session holder when only its in-session proof needs that session.
- Close leftover sessions, drafts and windows the lane opened before handing the scarce resource to the next lane, and record the closure in the progress log.
- Name the downstream chain a stalled lane is blocking when you report the stall, so the parent can reroute parallel work instead of waiting on the whole chain.

## Operating Rules
- GitHub work headless: `git`/`gh` CLI only, never the browser.
- One coordinator per track; workers fan out under it, never sideways.
- Lock writes are JSON via file tools/exec, never hand-edited prose.
- Production deploys of agent-authored commits need the recognized-author ritual (see references/deploy-ritual.md).
- Keep this file to the operational core; worked examples live in `references/`.
- **Alternative orchestration route:** if your runtime offers a deterministic workflow tool (code-defined fan-out/fan-in over child agents), prefer it over a coordinator + lock files for repeatable multi-agent automation where the plan should live in code (sweeps, audits, fixed fan-out patterns). The coordinator pattern here remains the right tool for judgment-heavy builds with evolving plans.

## Alternatives for better results
- Dispatch a recovery coordinator with a hard progress contract when a lane stalls, instead of restarting the whole build from scratch.
- Split a blocked lane into a session-bound lane and a parallel preparation lane, instead of idling every downstream item behind one session.
