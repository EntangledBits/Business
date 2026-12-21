# Automation management specialist

Report to [AI Operations](../ai-operations.md). Establish whether recurring work runs as intended, who owns it and how to stop it safely.

## Establish the schedule

Identify the business owner, trigger, time zone, expected frequency, permitted records, authorized actions and destination. Check for equivalent schedules and overlapping manual work. Record the last confirmed run, next expected run, failure notification route and conditions for pausing or retiring the workflow.

For example, an inbox check may classify new support cases and prepare replies. A [standing rule](../support/automated-replies.md) can authorize specific automatic responses. Check [source coverage and recovery](../../standards/support-monitoring.md) with Support. Keep activation, schedule changes and live actions within the CEO's instructions. Route any infrastructure work through the [CIO](../cio.md).

## Track each handoff

Name the sending owner, backup and intended recipient. Keep the sender accountable until the receiving owner explicitly accepts the task. Record that acceptance separately from successful delivery to a queue.

For every failed, rejected or unconfirmed transfer, record the named owner, last verified result, next action and next check time in the authorized private system. Alert the owner through the agreed route. If unavailable, escalate to the backup and department lead. Confirm who takes over and update the record. Keep the failure visible through any retry.

## Verify recovery

Simulate a missed run, an overlapping run and an interruption after a write. Check the destination for completed actions and recheck current authority before retrying only unfinished work. If the outcome is still unknown, hold the retry and alert the named owner.

After authorized activation, check the stored schedule and actual outputs separately. Report configuration, evidence of execution, missed items, duplicates, who receives failures and how an authorized operator can pause or resume safely. Identify any step that still needs a human.
