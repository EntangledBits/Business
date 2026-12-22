# Private handoffs and pending GitHub updates

Use this procedure for failed or unverified GitHub Project or Issue updates, changes to scheduled or queued actions and decisions to pause, stop or resume unfinished work. Keep GitHub as the source of truth for project tracking. Continue independent work whose scope and authority are clear.

## Where to look

Before opening private settings or records, confirm the project belongs to this business from the user's brief or verified project records. Verify access for the intended audience and scope, including other entries visible in a shared file. A shared workspace or engineering guide alone grants no access.

- For an unrelated project, uncertain membership or insufficient access, stay out of the business records. Use the project's own authorized private destination or a sanitized private session handoff to the requester. Use the project's designated owner in place of the COO.
- For a participating project with access, use the **Pending handoffs** and **Decision record** references in the business's [local settings](../localshared.example.md#pending-handoffs). If unset, use `.local/handoffs/pending.md` and `.local/handoffs/decisions.md` respectively under the verified business checkout. The defaults are private to one checkout only if its access controls allow it. Git ignores both files.

For work across machines, designate the same approved private locations in each checkout. Choose locations available during a GitHub outage. Never put private entries in committed files, examples or public issues.

## Protect shared records

For each file, designate one writer across all sessions and machines or use a store that rejects conflicting writes. Other owners pass changes to the writer and retain responsibility until accepted. Before creating a local file, check that its destination is private, writable, untracked and ignored. Create it only when needed.

Read the latest version before writing. Match stable IDs, preserve other entries and retain decision history. If another write intervenes, reload and reconcile both changes before saving. Read back the saved entry by ID and verify the intended change. If you cannot prevent lost updates or verify the result, keep the update pending and use the private fallback below.

## Record holds and queue changes

The COO promptly records decisions that change a scheduled or queued action or pause, cancel or resume unfinished work. This includes a hold on an assigned draft before anything is queued, even when no GitHub update is due. A tool interruption alone does not change the CEO's decision.

Include a stable ID, project, decision, source, time with time zone, limits, affected actions, owners and confirmations still needed. Reference an existing authorized decision record when available. Track each owner's acknowledgment and the verified status of work and schedules separately from the decision.

Tell the affected owners immediately. Before resuming, each owner checks the latest decision, existing assignments, work already done, applicable queues and current authority. Keep affected work on hold if the decision is missing or disputed. Promptly report missing access, any action still set to run and any intervention outside current authority. Recording a decision does not stop a schedule or authorize a restart.

## Record a pending update

When an authorized GitHub update fails or its outcome is unknown, record the following fields. The sending lead owns the update until a named recipient accepts it. Give the COO the location and entry reference. Update a matching entry instead of duplicating it on retry.

| Field | What to record |
| --- | --- |
| Reference | Stable entry ID, business or project, intended repository and Project or Issue reference if known |
| Last check | Timestamp with time zone, last verified remote state, failed operation and whether its outcome is unknown |
| Pending change | Intended update, supporting revision or safe evidence reference, current CEO decisions and limits |
| Outstanding work | Dependencies, actions still queued or paused, each owner's confirmed status and any gaps |
| Responsibility | Named owner, intended recipient, acceptance status, next action and next check time |

## Private fallback

Keep secrets, customer details and financial records in their approved systems. Use only references appropriate for the handoff audience. If the designated location is unavailable or a save is unverified, include the relevant sanitized fields in the private session handoff. Tell the COO which record could not be verified, who must carry it forward and where it can be recovered. Flag any gap a fresh session cannot discover on its own.

## Resume and reconcile

1. Apply the [access checks](#where-to-look) first. At session start, check holds and cancellations on unfinished work, decisions affecting queued actions and any pending updates for this project. Review handoffs supplied by the previous owner. Recheck the relevant records before retrying.
2. Recheck current authority, the latest remote record and actual work status. Search for an existing record if creation timed out. Preserve intervening edits and resolve material conflicts with the COO. Do not repeat a deployment, payment or customer contact to repair a missing tracking entry.
3. Apply only missing, authorized updates. Read back each affected Issue and Project separately. Mark the entry reconciled with a timestamp and verified references only after confirming the result. Keep any unverified portion pending with its owner and next check.

For example, if a launch pause reached the Issue but the Project update timed out, confirm the pause with each release owner. On reconnect, check both records and update only the missing status. The pause remains in force.
