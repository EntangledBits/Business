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

## Support sources

Optionally point to the private [support source inventory](standards/support-monitoring.md#1-map-each-source). Replace these placeholders locally. This section does not activate monitoring or authorize contact.

| Product | Source | Private inventory reference | Support owner |
| --- | --- | --- | --- |
| Example application | Support inbox and website form | Approved mailbox routing record | Assigned support owner |
| Example game | Store reviews and community reports | Approved channel list | Assigned support owner |

## Local notes

Include any machine-specific setup details the team needs to work in this checkout.
