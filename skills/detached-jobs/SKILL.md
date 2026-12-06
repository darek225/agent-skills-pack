# Detached Background Jobs

## Give every launch a survival contract

- Write the survival contract before launching any job that will outlive the current turn, such as a detached process, a nohup script, a background exec, or a long puller, sweep, or enrichment run.

- Record in the contract the checkpoint file path, what counts as progress, the expected duration, the update interval, and the exact output artifact that proves completion.

- Prefer a tracked route whose completion or death is delivered automatically, such as tracked background work, a chat tracked subagent, or a supervised service with a failure watchdog.

- Never launch a bare detached job whose only reporting plan is to report on completion, because a job that dies delivers nothing and its silence reads as still running.

- Pair any unavoidable bare detached launch with a cheap deterministic stale check, such as a hook poll over the checkpoint file, that wakes an agent only when the checkpoint goes stale or the job ends without its artifact.

## Checkpoint progress on disk

- Update the checkpoint at launch, at each meaningful batch, and on completion or failure, with the epoch time, the status, the processed count, and the last item or batch finished.

- Make batches idempotent and resumable from the last checkpointed batch, so a relaunch after a death redoes no completed work and skips none.

- Read status from the checkpoint file and the output artifact on disk, never from a process list alone and never from the job summary alone.

- Treat a checkpoint older than its stated update interval, or a job past its expected duration with no update, as dead until a live check proves otherwise.

## Recover from death without losing work

- Inventory open detached jobs from their checkpoint files after any VM replacement, session restart, or unexplained silence, before starting replacement work.

- Relaunch a dead job through a tracked route, record the known or suspected cause of death in the checkpoint, and name the batch it resumed from.

- Verify any reported result on disk before relaying its numbers, by confirming the output file exists and the checkpoint folds to the claimed tally.

- Report a death and its relaunch to the user in the same session you find it, instead of waiting for the user to ask why nothing arrived.

## Report status from a fresh check

- Answer every status question with a fresh checkpoint read that names the checkpoint age, the last progress count, whether the process is alive, and what remains.

- Say unchecked when no check has run yet, then run the check in the same turn rather than describing the job as probably still running.

## Alternatives for better results

- Run recurring deterministic work under an OS service and timer with a failure only watchdog instead of as a detached job, so restarts are supervised by the system rather than by memory.

- Keep work that fits in one session in the foreground or in a tracked subagent, and detach only work whose runtime genuinely exceeds the turn.

- Split a very long job into smaller checkpointed batches when a single run would leave a stale check with nothing useful to report.
