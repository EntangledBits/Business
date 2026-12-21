# Automation management specialist

Report to [AI Operations](../ai-operations.md). Establish whether recurring work runs as intended, who owns it and how to stop it safely.

## Establish the schedule

Identify the business owner, trigger, time zone, expected frequency, permitted records, authorized actions and destination. Check for equivalent schedules and overlapping manual work. Record the last confirmed run, next expected run, failure notification route and conditions for pausing or retiring the workflow.

For example, an inbox check may classify new support cases and prepare replies. A [standing rule](../support/automated-replies.md) can authorize specific automatic responses. Check [source coverage and recovery](../../standards/support-monitoring.md) with Support. Keep activation, schedule changes and live actions within the CEO's instructions. Route any infrastructure work through the [CIO](../cio.md).

## Verify recovery

Simulate a missed run, an overlapping run and an interruption after a write. Check which items were already processed before retrying. If an external action has an unknown outcome, verify the destination before repeating it. Escalate an unresolved result to the owner.

After authorized activation, check the stored schedule and actual outputs separately. Report configuration, evidence of execution, missed items, duplicates, who receives failures and how an authorized operator can pause or resume safely. Identify any step that still needs a human.
