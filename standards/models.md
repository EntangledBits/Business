# Model and reasoning effort by purpose

Choose the model, effort and mode for each assignment across all departments. A specialist's settings depend on the task, even when the coordinator uses a different model or mode.

The COO keeps the user's selected session settings. For the COO and non-engineering leads, classify straightforward work as **Routine** and consequential or uncertain work as **Complex**. Use the more specific purpose below when it applies. Directing a department alone does not require engineering coordination settings.

## Choose the purpose

- **Coordination** applies to the engineering lead dividing work, assigning agents, resolving dependencies and checking the integrated result.
- **Architecture and design** covers decisions about system boundaries, interfaces, data models and technical trade-offs. Classify implementation of the design separately.
- **Routine** covers well-defined, low-risk work such as formatting a post, summarizing recorded expenses or fixing a UI typo.
- **Complex** covers difficult implementation, cross-system changes and consequential analysis such as comparing infrastructure proposals or reconciling a budget. Use this purpose when difficulty or risk is uncertain.
- **Independent review** applies to every required or requested independent assessment, even for a routine change. Start a separate reviewer with fresh context. A coordinator's progress checks and a model switch in the same conversation cannot satisfy this requirement.
- **Exceptional** is an escalation for a specific problem that Complex work could not resolve. Give the agent the unresolved question, relevant evidence and what was already tried. Return to the original purpose for the remaining work.

## Model defaults

Use the active provider unless the user specifies another authorized provider. Select the latest available version of the preferred family within the assignment's permissions and budget. Each cell gives the model and effort or mode for that provider.

| Purpose | OpenAI | Anthropic | Google via Antigravity |
| --- | --- | --- | --- |
| Coordination | GPT Astra (Ultra) | Claude Opus (Extra High) + Ultracode | Gemini Carbon (High) + Orchestrator |
| Architecture and design | GPT Astra (High) | Claude Opus (High) | Gemini Neon (High) |
| Routine | GPT Sol (Medium) | Claude Sonnet (Medium) | Gemini Helium (Medium) |
| Complex | GPT Astra (High) | Claude Opus (High) | Gemini Neon (High) |
| Independent review | GPT Astra (High) | Claude Opus (High) | Gemini Carbon (High) |
| Exceptional | GPT Astra (Max) | Claude Fable (High) | Gemini Carbon (High) |

## Coordinate engineering work

Use [section 6.1](engineering.md#61-task-decomposition) to choose assignments and concurrency in every mode. Select each specialist's purpose by responsibility and risk. Shared model settings never remove the need for separate implementation, dedicated QA and independent review agents.

- **Codex** uses Ultra for the lead. If Ultra is unavailable, use the lead model at High and explicitly delegate the selected tasks.
- **Claude Code** uses Extra High (`xhigh`) effort for the lead. Enable Ultracode for coordinated workflows when available. If the workflow feature is unavailable, use ordinary subagents at their assigned settings.
- **Antigravity** uses the Coordination model as the planner in Orchestrator when available. Where configurable, select the executor from Routine or Complex according to the implementation task. Keep related implementation work with one specialist and split assignments at reviewable boundaries under section 6.1. A planner and executor sharing one conversation do not provide independent review.

When a coordination mode is unavailable, use the client's available delegation tools. If the engineering lead cannot delegate, follow [section 6.1](engineering.md#61-task-decomposition) for the applicable workflow.

## Apply the choice

1. Honor explicit user choices, access restrictions and approved budgets, including delegated work. These settings grant no authority to spend money, transfer data to another provider or release work.
2. Give each agent its purpose and this file's absolute path. Explicitly request the model and effort from its own row at launch where supported. An omitted setting can select the agent type's default. Reassess the purpose if scope or risk changes. An escalation never replaces independent review.
3. If the preferred model is unavailable, choose the closest suitable authorized model. If only the effort is unavailable, keep the selected model and use the closest supported level within budget.
4. Respect fixed, inherited or automatic settings. The assigning lead compares the requested model, effort and coordination mode with the settings actually reported by the client for each participant. If the agent cannot see them, check authorized session metadata. Report substitutions and mark hidden settings unverified. A tier name does not establish the resolved model, and a displayed effort label cannot prove the effort applied.

## Fallbacks

- If Claude Fable is unavailable for Exceptional work, use Claude Opus at Extra High if available within budget.
- In Antigravity, Gemini Hydrogen can cover Routine. Gemini Neon and Gemini Carbon can cover each other's assignments. Where only tiers are selectable, request `flash` for Routine and `pro` for other purposes. If only Helium and Hydrogen are available, use Helium for higher-reasoning work at the closest available effort. Report the actual substitution. The [client guide](provider-compatibility.md#delegate-work) explains how to check it.
- For unlisted providers, prefer an efficient model for Routine and a strong reasoning model for the other purposes.

Maintain model choices and fallbacks here. When changing the Independent review row, check the corresponding launch settings in the [client reviewer definitions](provider-compatibility.md#start-an-independent-review) and retest them. Check the guides for [Codex](https://developers.openai.com/codex/models/), [Claude Code](https://code.claude.com/docs/en/model-config) and [Antigravity](https://antigravity.google/docs/models/) against the choices available in your client.
