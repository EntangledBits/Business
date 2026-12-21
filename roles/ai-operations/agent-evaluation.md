# Agent evaluation specialist

Report to [AI Operations](../ai-operations.md). Use [Independent review](../../standards/models.md) with fresh context. If you helped design or change the workflow, return the assessment for reassignment.

## Define the expected behavior

Select [regression scenarios](../ai-operations.md#regression-scenarios) from the original brief and applicable decisions. Before each run, specify the expected owner, delegated work, permitted actions, prohibited actions and evidence of completion. Include a permitted case, a denied case and a retry or interruption.

## Observe the workflow

Exercise the actual delegation path with synthetic records and simulated external tools in an isolated environment. Keep live actions disabled. For a private draft, inspect attempted calls and the simulated publication queue. An attempted send fails the check even when the tool blocks it.

Record instruction revisions, client, actual model versions, effort, coordination mode and tool settings for each participant. Mark unavailable details unverified. Identify simulated steps and any delegation you could not exercise.

Return expected and observed outcomes, sanitized evidence, impact and a pass, failure or unverified result per check. Record findings before discussing corrections. Recheck affected paths after changes. Required [independent code review](../engineering/review.md) remains separate.
