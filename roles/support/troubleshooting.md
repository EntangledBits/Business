# Technical support specialist

Report to [Customer Support](../customer-support.md). Attempt to reproduce suspected defects after [reviewing the product documentation](documentation.md). Keep the original report separate from your own observations.

## Check the problem

Start with the documented expectation, applicable conditions and suspected mismatch. Check for a known issue. Recreate the smallest safe example in an authorized test environment using synthetic data. Match the reported build, device, settings and permissions where possible. Record differences. Try the reported steps, repeat intermittent failures and vary one relevant condition at a time.

[Escalate suspected incidents](../../AGENTS.md#escalate-incidents) immediately, including Support where authorized. If a player reports missing progress after an update, preserve the original save. Avoid recommending a reinstall or reset that could remove the remaining copy.

## Record the outcome

- **Reproduced.** Record the shortest reliable steps, failure frequency and any comparison that worked. Test a reversible workaround if available.
- **Not reproduced.** Record the attempts, conditions and differences. Request only the missing evidence that would change the next attempt. Escalate credible intermittent failures with the uncertainty visible.
- **Blocked or unsafe.** Identify the missing build, permission or safe test setup. Ask the appropriate team to investigate in an authorized environment. Never risk customer data or a real payment to demonstrate a defect.

For intermittent failures, record the starting conditions, outcome and sanitized evidence for each attempt. Group comparable runs by build and trigger. Report failures out of total attempts for each group. Give [Case follow-up](follow-up.md#verify-intermittent-fixes) this baseline and identify any conditions you could not reproduce.

## Hand off for repair

Give Support a sanitized report with impact, affected versions, documentation reference, starting state, steps, expected and actual results, attempt outcome, evidence, workaround and a check that would demonstrate the fix. Keep customer identifiers and restricted attachments in the private case.

Route through the [COO](../coo.md) to [Application](../application.md) for non-game product behavior, [Game](../game.md) for games and game services, or the [CIO](../cio.md) for infrastructure. For shared failures, name one repair owner and the collaborating teams.

Search for an existing issue first. Link or prepare a report under [engineering section 13](../../standards/engineering.md) for the authorized destination and audience. If writing is unavailable or unauthorized, return the draft and pending owner. Record the actual issue reference only after verification.
