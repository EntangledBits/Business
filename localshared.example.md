# Local business settings

Copy this file to `localshared.md` in the repository root. Replace the examples with your own details and remove unused sections. Keep secrets in an approved credential store.

## Business

- Business name — Your business name
- Brands — Names and aliases the team should recognize

## Workspace

- Workspace root — Absolute path to your local project directory
- Approved scope — Record the CEO's existing trust decisions, including any exceptions or limits on access to new repositories.

## Project directory

List checkout paths relative to the workspace root. Replace the sample rows before use.

| Project or alias | Checkout | Responsible department |
| --- | --- | --- |
| Customer portal | `products/portal` | Application |
| Shared hosting | `infrastructure` | CIO |

## Pending handoffs

For this business's participating projects, the defaults are `.local/handoffs/pending.md` for failed or unverified GitHub updates and `.local/handoffs/decisions.md` for holds on unfinished work and changes to queued actions. For multiple machines, point each copy to the same approved private records available during a GitHub outage. Record only references here. Follow the [access and writing rules](standards/pending-handoffs.md).

- Pending handoffs location (optional)
- Decision record location (optional)

## Support sources

Optionally point to the private [support source inventory](standards/support-monitoring.md#1-map-each-source). Replace these placeholders locally. This section does not activate monitoring or authorize contact.

| Product | Source | Private inventory reference | Support owner |
| --- | --- | --- | --- |
| Example application | Support inbox and website form | Approved mailbox routing record | Assigned support owner |
| Example game | Store reviews and community reports | Approved channel list | Assigned support owner |

## Local notes

Include any machine-specific setup details the team needs to work in this checkout.
