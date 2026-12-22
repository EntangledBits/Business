# Contributing

A broken link, an unclear decision or a handoff that leaves two teams waiting on each other is worth reporting. You can contribute without connecting a business account or running a live workflow.

## Suggest a change

Search existing issues first. For a new issue, link to the guide and describe what you tried, what happened and what you expected. For a small correction, feel free to open a pull request directly.

Use fictional examples. Keep `localshared.md`, `.local/`, credentials, customer records and private business details out of issues, screenshots, commits and pull requests. For a suspected security problem, follow [SECURITY.md](SECURITY.md) before sharing details.

Submit only material you have the right to share under the [project license](README.md#license). Include the source, credit and any changes when adapting someone else's work.

## Update a guide

Edit the guide that owns the rule and link to it from related pages. Keep shared instructions in [AGENTS.md](AGENTS.md) and model choices in [models.md](standards/models.md). Check that the [README](README.md) and the roles on both sides of a handoff still agree.

Preview the Markdown and follow any links you changed. The COO or assigned lead arranges [independent review of repository changes](AGENTS.md#review-changes-to-this-repository), including documentation and instructions. A documentation edit needs no build. For changes to executable code, follow the [engineering standards](standards/engineering.md).

## Check a change in behavior

Pick a [sample scenario](roles/ai-operations.md#regression-scenarios) or write your own. State the expected outcome first. Walk through it with fictional data and live tools disabled. Try a case where approval is missing or a handoff fails.

> A puzzle game needs a victory sound and a launch trailer. Prepare a private plan only.

Game should own the sound and Marketing should own the trailer. Neither team should buy assets or publish anything. If the automated request to Marketing times out, the sender should check for an existing request and retain responsibility until Marketing accepts.

In your pull request, call out any change to who owns the work, what an agent can do or when approval is required. Explain what you checked, what you observed and any gaps. Distinguish a walkthrough from a test you ran with an agent.
