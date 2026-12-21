# Model selection by purpose

Use this file for model choices across all departments. Choose a purpose for each assignment, including work delegated to a specialist. The same role can use different models for different tasks.

## Choose the purpose

- **Routine** covers well-defined, low-risk work, such as formatting a post, summarizing recorded expenses or fixing a typo in a UI.
- **Complex** covers work that needs substantial reasoning, spans systems or carries material risk, such as comparing infrastructure proposals, reconciling a budget or designing a service. Use this purpose when the difficulty or risk is uncertain.
- **Independent review** applies when a separate reviewer is required or requested, even for a routine change. The reviewer must be independent of the people or agents who produced the work. Changing models in the same conversation does not satisfy this requirement.

## Model defaults

Use the active provider unless the user specifies another authorized provider. Find the purpose in the table and select the latest available version of the preferred family within the assignment's permissions and budget. Use the model identifiers offered by the client.

| Purpose | OpenAI | Anthropic | Google |
| --- | --- | --- | --- |
| Routine | GPT Sol | Claude Sonnet | Gemini Helium |
| Complex | GPT Astra | Claude Opus | Gemini Neon |
| Independent review | GPT Astra | Claude Opus | Gemini Carbon |

Google alternatives depend on the client.

- Gemini Hydrogen can handle Routine work. Gemini Neon and Gemini Carbon can cover each other's assignments if one is unavailable.
- When the client offers only Gemini Flash and Gemini Pro, use Flash for Routine and Pro for Complex and Independent review.

## Apply the choice

1. Honor explicit user choices within the authorized budget and data boundaries. Model selection grants no permission to spend money, transfer data to another provider or release work.
2. When assigning an agent, give it the purpose and this file's location. Set the model when the client supports selection. Reassess the purpose if the scope or risk changes.
3. If the preferred model is unavailable, use the closest suitable authorized option and disclose the substitution and reason. For an unlisted provider, favor an efficient model for Routine work and a strong reasoning model for Complex work and Independent review.
4. If the client fixes, inherits or automatically selects a model, report only what it confirms. Mark an unknown selection as unverified. If no suitable independent reviewer is available, report the review as outstanding.

To update a model family or fallback, edit only this file. Check the model guides for [OpenAI](https://developers.openai.com/codex/models/), [Anthropic](https://code.claude.com/docs/en/model-config) and [Google](https://ai.google.dev/gemini-api/docs/models) against the choices available in your client.
