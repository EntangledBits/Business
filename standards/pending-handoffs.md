# Pending handoffs when GitHub is unavailable

Use this procedure when an authorized Project or Issue update fails or its outcome is unknown. Keep GitHub as the source of truth for project tracking. Continue independent work whose scope and authority are clear.

## Where to look

Use the **Pending handoffs** location in this business's [local settings](../localshared.example.md#pending-handoffs) when configured. Otherwise use `.local/handoffs/pending.md` under the checkout containing this guide's root [AGENTS.md](../AGENTS.md). Resolve this location from the business checkout even when working in a separate product repository.

The default is local to one checkout. Git ignores it. For work across machines, designate the same approved private location in each checkout. Use a location available during a GitHub outage. Never put pending updates in committed files, examples or a public issue to get around an access problem.

## Record a pending update

The sending lead owns the update until a named recipient accepts it. Give the COO the location and entry reference. Create the default file only when needed, after checking that the destination is private, writable, untracked and ignored. Preserve existing entries. Update a matching entry instead of duplicating it on retry.

| Field | What to record |
| --- | --- |
| Reference | Stable entry ID, business or project, intended repository and Project or Issue reference if known |
| Last check | Timestamp with time zone, last verified remote state, failed operation and whether its outcome is unknown |
| Pending change | Intended update, supporting revision or safe evidence reference, current CEO decisions and limits |
| Outstanding work | Dependencies, actions still queued or paused, each owner's confirmed status and any gaps |
| Responsibility | Named owner, intended recipient, acceptance status, next action and next check time |

Keep secrets, customer details and financial records in their approved systems. Use only references appropriate for the handoff audience. If the designated location is unavailable, include the same sanitized fields in the private session handoff. Tell the COO which record could not be saved, who must carry it forward and where it can be recovered. Flag any gap a fresh session cannot discover on its own.

## Resume and reconcile

1. Check the designated location at the start of a session and before retrying an update. Match the business and project. Review any pending entries supplied by the previous owner.
2. Recheck current authority, the latest remote record and actual work status. Search for an existing record if creation timed out. Preserve intervening edits and resolve material conflicts with the COO. Do not repeat a deployment, payment or customer contact to repair a missing tracking entry.
3. Apply only missing, authorized updates. Read back each affected Issue and Project separately. Mark the entry reconciled with a timestamp and verified references only after confirming the result. Keep any unverified portion pending with its owner and next check.

For example, if a launch pause reached the Issue but the Project update timed out, confirm the pause with each release owner. On reconnect, check both records and update only the missing status. The pause remains in force.
