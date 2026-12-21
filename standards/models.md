# Model and reasoning effort by purpose

Choose a model and reasoning effort by purpose for each assignment across all departments, including work delegated to specialists. The same role can use different settings for different tasks.

## Choose the purpose

- **Routine** covers well-defined, low-risk work, such as formatting a post, summarizing recorded expenses or fixing a typo in a UI.
- **Complex** covers work that needs substantial reasoning, spans systems or carries material risk, such as comparing infrastructure proposals, reconciling a budget or designing a service. Use this purpose when the difficulty or risk is uncertain.
- **Independent review** applies when a separate reviewer is required or requested, even for a routine change. The reviewer must be independent of the people or agents who produced the work. Changing models in the same conversation does not satisfy this requirement.

## Model defaults

Use the active provider unless the user specifies another authorized provider. Find the purpose in the table and select the latest available version of the preferred family within the assignment's permissions and budget. Use the model identifiers offered by the client.

| Purpose | Reasoning effort | OpenAI | Anthropic | Google |
| --- | --- | --- | --- | --- |
| Routine | Medium | GPT Sol | Claude Sonnet | Gemini Helium |
| Complex | High | GPT Astra | Claude Opus | Gemini Neon |
| Independent review | High | GPT Astra | Claude Opus | Gemini Carbon |

Use the effort in the assignment's row for every provider, including fallback models. The client may call this setting reasoning effort, effort or thinking level. For an independent review, use the review row regardless of the original task's effort.

Google alternatives depend on the client.

- Gemini Hydrogen can handle Routine work. Gemini Neon and Gemini Carbon can cover each other's assignments if one is unavailable.
- When the client offers only Gemini Flash and Gemini Pro, use Flash for Routine and Pro for Complex and Independent review.

## Apply the choice

1. Honor explicit user choices for model and effort within the authorized budget and data boundaries. Neither setting grants permission to spend money, transfer data to another provider or release work.
2. Give each agent the purpose and this file's location. Set the model and effort for that assignment wherever the client supports each choice. Reassess both if the scope or risk changes.
3. If the preferred model is unavailable, use the closest suitable authorized option and disclose the substitution and reason. For an unlisted provider, favor an efficient model for Routine work and a strong reasoning model for Complex work and Independent review.
4. If the requested effort is unavailable, keep the selected model and use the closest supported level within budget. Disclose the substitution and reason.
5. If the client fixes, inherits or automatically selects either setting, respect that behavior. Report the model and effort separately, marking any setting the client does not confirm as unverified. If no suitable independent reviewer is available, report the review as outstanding.

To update a model family, effort level or fallback, edit only this file. Check the guides for [OpenAI](https://developers.openai.com/codex/models/), [Anthropic](https://code.claude.com/docs/en/model-config), [Google](https://ai.google.dev/gemini-api/docs/models) and [Antigravity thinking levels](https://antigravity.google/docs/models/) against the choices available in your client.
