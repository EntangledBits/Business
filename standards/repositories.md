# Working across repositories

## Locate the right checkout

Start with the CEO's brief and the relevant project records. A product and its infrastructure can share one repository or use separate checkouts. Identify the owner of each change before assigning work.

Before opening private settings or handoffs, confirm from the CEO's brief or verified project records that the project belongs to this business and the assignment permits access to those records. Workspace trust alone does not establish membership. If either check fails or remains uncertain, leave those records unopened and use only the brief and authorized project evidence.

After these checks, consult `localshared.md` beside the shared [business instructions](../AGENTS.md) for the [local business settings](../README.md#local-business-settings). Resolve relative project paths from the workspace root specified there. If the file is missing or a project is unlisted, use the supplied path or locate the checkout within the approved workspace. Honor standing trust decisions for current and future repositories within their stated scope. Do not infer permission to search every parent folder or to share data between businesses.

When starting directly in a connected checkout, the COO uses that checkout to identify the default project. The department listed in the project directory usually owns delivery. The COO selects departments for the actual request. For example, a store listing requested from a game repository goes to Marketing, with Game supplying verified product details.

Resolve links and junctions. If a path leads outside the approved workspace, verify that the assignment covers the destination separately. Check the Git root, remote identity when available and project documentation. Folder names alone can be misleading. Ask the COO to resolve genuine ambiguity before writing. Keep credentials out of project mappings and reported URLs.

## Give each agent a precise assignment

- The COO names the absolute checkout path, target branch or issue, responsible lead, owned files or components, dependencies, expected checks and approval boundaries. Give agents absolute paths to the shared instructions, applicable role files and standards. For a [specialist created for one assignment](../AGENTS.md#assign-specialists), the lead supplies specific instructions and the absolute path to the department guide for context.
- Read the applicable instructions from the target root through the directories being changed, including any `AGENTS.override.md`, `AGENTS.md` and build guidance. For code, read the [engineering standards](engineering.md) in full and follow the applicable companion guides in section 2 alongside local conventions. Resolve guide links relative to `engineering.md`. Surface consequential conflicts before the affected change.
- Inspect the branch, worktree, outstanding changes, integration target and deployment triggers in **each** repository. Run `git status --short --branch` from the verified checkout. Never assume the current shell points at the product.
- Keep product code and deployments in their owning repositories. Use this repository for shared instructions. Never nest or copy another repository here just to gain write access. If access is missing, continue read-only analysis and other authorized work. Report the exact target and missing capability to the COO.

## Coordinate changes

The CIO owns infrastructure and the delivery lead owns product behavior. When both need one repository, agree on file ownership and one integration coordinator for that repository. Apply the engineering workflow separately to each code repository. Keep credentials, configuration values and sensitive evidence in their approved stores.

For cross-repository work, agree on interfaces, configuration keys, compatibility, order of deployment and rollback before changing either side. Verify each repository and the combined behavior. Return repository-specific links, revisions, checks, remaining dependencies and live effects to the COO. A successful merge in one repository cannot establish completion in the others.
