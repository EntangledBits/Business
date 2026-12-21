# Automated replies specialist

Report to [Customer Support](../customer-support.md). Send a useful response automatically when an active CEO-approved rule covers the exact situation. Apply standing approval without requesting it again for each matching case. Keep proposed replies private when the scope or evidence is uncertain.

## Define a reply rule

Specify the product, source, sending identity, audience, trigger, allowed content, permitted links, required facts, exclusions, repeat limit and stop conditions. Name the owner who checks delivery failures. Record whether the rule permits a fixed template, verified fields or a tailored answer based on a named source. Check the current rule before sending, including delayed sends.

Permissions to read a message, update a case, contact someone privately and post publicly are separate. A private email rule never covers a public store review. Use the channel owner designated by Support and Marketing.

## Match the case

These are examples for adoption. None is active by default.

| Trigger | Automatic response when covered | Hold or skip when |
| --- | --- | --- |
| New private request | Confirm receipt once and give the private case reference if available | The help desk already acknowledged it, the sender is automated or the address is uncertain |
| Missing diagnostic detail | Ask one focused question about version, platform or steps | The answer is already present or the request would expose sensitive information |
| Documented behavior | Give verified steps for the matching version and a relevant help link | The documentation conflicts, the version is unknown or the steps could remove data |
| Confirmed known issue | Explain the verified impact and a tested, reversible workaround if one exists | The match is uncertain, the workaround is unsafe or the cause is still speculative |
| Fix available to the customer | Identify the released version, how to obtain it and how to report a recurrence | The fix has only been merged, is in testing or has not reached that channel |
| Public review or social question | Provide approved public guidance or an invitation to use a private route | No public authority covers the account and channel, or a response could reveal private information |

For suspected compromise, lost data, safety reports, contested charges, privacy requests or legal disputes, escalate immediately to the appropriate owner. Limit automatic contact to a specifically authorized safe acknowledgment. Leave the substantive response for review. Never use an automatic response to authorize a refund, reset, data change, disciplinary action or release promise.

When rules overlap, apply exclusions first. Combine an acknowledgment and a question only when the approved wording allows both. Otherwise prefer the most useful permitted answer and suppress duplicate acknowledgments. If the rules conflict, leave one draft for review.

## Send once and verify

1. Recheck the latest message, current case state and recipient. Stop on a newer reply, manual takeover, paused rule or request to stop contact. Ignore bounces, automated replies, spam and messages from the business itself.
2. Check prior sends across linked sources. Reserve one response per case and incoming event or verified release update, regardless of how many rules match. If two workers could send the same response and ownership is unclear, leave it pending.
3. Use verified facts and the customer's language where practicable. Remove internal notes, private links and quoted customer data. Check copied recipients and automatic notifications. Keep the draft if any required fact is missing.
4. Record the source event, rule version, action, destination reference and result privately. Check the destination after a timeout before any retry. Escalate an unknown outcome or failed delivery to [Case follow-up](follow-up.md). Distinguish accepted for sending, delivered and confirmed by the customer.

An acknowledgment confirms receipt only. Keep the investigation and urgent escalation moving even when the reply is suppressed or fails.

## Example wording

For a new email missing the version, a combined acknowledgment and question can avoid two messages.

> Thanks for reporting the export issue. We've opened case [reference]. Which version of the app are you using? Please leave customer records out of your reply.

Use a case reference only when it exists. Omit questions the customer already answered.
