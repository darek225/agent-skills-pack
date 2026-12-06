# Blank-slate persona testing

## Define divergent personas

- Pick two to four personas with genuinely different intents toward the app, such as a supporter, a critic, and a neutral newcomer, and give each a concrete goal that stresses a different path through the product.

- Start every persona from a blank slate: fresh session, no shared state, no seeded data that the real user would not have. A persona that inherits another run's context is not blank slate.

- Keep each persona's intent fixed for the run so the same path can be re-run after a fix and the results compared.

## Execute every check, never read it

- Record each check as an executed proof row: the action or endpoint you hit, the status or outcome, and the data you actually observed. A defect or a fix exists only when a row shows it.

- Treat anything verified only by reading code as a hypothesis, not proof. The standing rule is that anything only read in code but never executed counts as not proven.

- Treat a check that returns success when its precondition is missing as untested, not passing. A silent fallback to a happy path hides the exact defect you are hunting.

- When your tooling cannot execute a check, such as a POST the network path swallows, mark that check NOT PROVEN and say what blocked it. Never mark a blocked check as passing, failing, or secure by assumption.

## Inventory what was never exercised

- Before reporting a cycle complete, list every feature, control, and workflow the personas did not exercise, drawn from the app surface itself rather than from the paths the personas happened to take.

- Give each unexercised item its own executed probe as a real user would perform it, such as a partner-window bid, an access log view, a suspend and reinstate, a repost from a template, or a board Move control used through the interface.

- Declare the exceptions up front before probing, naming which items cannot be exercised and why, so a gap is a stated decision rather than a silent omission.

- Verdict an item NOT A FEATURE when the probe shows the mechanic does not exist in the product at all. That verdict is distinct from NOT PROVEN, which means the mechanic may exist but the check could not be executed.

- Verdict an item STILL NOT PROVEN when tooling blocks the probe, and name the blocking tooling in the proof row instead of dropping the item from the report.

## Verify fixes against live state

- After each fix, re-run the persona path that exposed the defect against the deployed build and record the new proof row before reporting anything.

- Report a fix as done only when the re-run shows the defect gone in live state. A patch that looks right in a diff is still unproven until the persona path runs clean.

- Keep phases small and deployable so each fix can be verified on its own before the next one lands.

## Report what ran and what did not

- Publish the results as one table per cycle: each check, its proof row, and its verdict. Verdicts are PASS, FAIL, NOT PROVEN, or NOT A FEATURE, and nothing else.

- Name the honest gaps at the top of the report: blocked checks, paths no persona covered, features found absent, and assumptions you did not test. A gap stated plainly is a finding in itself.

- Save the full results to a dated file in the project's docs so a later retest can diff against them.

## Alternatives for better results

- Run a critic persona first when time is short, since hostile intents find the defects a happy path never touches.

- Reset the test environment to a known state before a quantitative retest so numbers from different cycles are comparable.
