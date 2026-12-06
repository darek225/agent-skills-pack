# Evidence-Graded Research Builds

## Set the evidence contract before the build

- Give every research build an output contract: each entry needs a source citation, and each identifier (profile URL, email, account handle) needs a flag saying whether it was actually seen. An entry without a citation is a guess, not a result.

- Ban padding to target counts. If the quota says 250 and the evidence says 157, report 157 and say the quota was not met. Assembling to a target by inventing entries is fabrication.

- Never synthesize identifiers. Leave a URL or email blank when it was not seen. A guessed profile URL is worse than a missing one because it passes as verified downstream.

## Run one builder, then verify independently

- Run each research seed build through one builder agent, not a fan-out whose assembly step merges unchecked worker outputs. One builder keeps one standard for what counts as evidence.

- Before the build, write the self-check it must pass: every cited URL must appear in the build's own logs or saved sources, and the count claimed must equal the count on disk. Run the check against the files with `grep` or a script, never against the builder's summary.

- Re-enable the downstream consumer only after the self-check passes on disk. A consumer that fires on an unverified queue inherits the fabrication.

## Report gaps honestly

- Report misses as misses: inputs that failed, fields left blank, targets not met. Name the failed inputs so the next run can retry them instead of inventing them.

- Keep the rebuild audit short: what was purged, what was rebuilt, what was verified, and the exact command that verified it.

## Alternatives for better results

- Split a large seed build into smaller batches and verify each batch before starting the next. Smaller batches make fabrication visible early.

- Prefer sources that list the identifier plainly over sources that need pattern-guessing. A listed email beats a name-guessed one.
