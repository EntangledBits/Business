# Provider compatibility

Use the [same business rules](../AGENTS.md) and [roles](../README.md#who-owns-what) in Codex, Claude Code and Google Antigravity. For Google, run the workflow only in Antigravity. Gemini is the model family. The standalone Gemini app and Gemini CLI are outside this workflow.

## Load the shared instructions

Open the verified [project root](repositories.md#locate-the-right-checkout). In a connected project, its own `AGENTS.md` leads to the shared Business checkout. Follow the [setup and worktree instructions](../README.md#starting-directly-in-a-product-repository) for that link. Keep project additions in the project.

| Client | Where to check |
| --- | --- |
| [OpenAI Codex](https://developers.openai.com/codex/guides/agents-md/) | Check the instruction chain from the root to the working directory. An active `AGENTS.override.md` takes precedence over `AGENTS.md` in the same directory. |
| [Anthropic Claude Code](https://code.claude.com/docs/en/memory) | In a fresh session, run `/context all`. Check **Memory files** for [CLAUDE.md](../CLAUDE.md) and verify its import reaches the shared rules. The `/memory` list can include files that do not exist. |
| [Google Antigravity](https://antigravity.google/docs/rules/) | Inspect **Plugins → Installed → Skills & Rules**. Antigravity loads the root `AGENTS.md` directly. It resolves `@./AGENTS.md` in [GEMINI.md](../GEMINI.md) to a path without inserting another copy of the rules. |

Confirm which project, role and instructions actually reached each agent. Check overrides, access, truncation and stale sessions if something is missing. Give the agent verified absolute paths for a manual retry. Record automatic loading and manual recovery separately. Follow the [missing guide procedure](../AGENTS.md#verify-access-and-required-guides) for unresolved gaps.

## Delegate work

Apply the [assignment rules](../AGENTS.md#assign-the-work) and [model choices](models.md#apply-the-choice). Confirm the lead can launch specialists. In Claude Code, select a lead with the `Agent` tool when nesting is needed. A workflow worker may lack it even when the parent can delegate. If Marketing cannot launch Social Media, [restore delegation for Marketing or report the blocker](../AGENTS.md#when-delegation-is-limited). The COO cannot launch Social Media.

In Antigravity, a launcher may offer only `inherit`, `flash_lite`, `flash` or `pro` without a separate effort control. In one run, `flash` selected Hydrogen High and `pro` selected Helium Extra High. These mappings can vary. Follow the [model fallbacks](models.md#fallbacks).

The assigning lead checks the client's agent details or permitted run metadata for the resolved settings. If only a transcript contains them, use an authorized view limited to that run's metadata. Keep transcript locations and other agents' conversation IDs out of review assignments. Leave hidden settings unverified.

## Start an independent review

Follow the [shared reviewer role](../roles/reviewer.md) for each new review. Provide the role's verified absolute path, all required guide paths and the actual review inputs. The restricted reviewers below cannot fetch a PR or run Git. Give them the full diff and approved files directly.

### Choose the client controls

- **[Codex](https://developers.openai.com/codex/subagents/)** — Disable history inheritance explicitly where available, for example `fork_turns="none"`. Inspect the new agent thread. Subagents inherit the parent sandbox. For enforced read-only access, start a separate clean read-only session when the parent permits writes. A custom agent file cannot give the child a separate sandbox.
- **[Claude Code](https://code.claude.com/docs/en/sub-agents)** — Request a new non-fork [business-reviewer](../.claude/agents/business-reviewer.md). It selects only `Read`. A shell can still modify files even if edit tools are missing. Plan and Explore may skip project instructions. In Auto mode, the parent can override a subagent's permission mode. Check the actual tool list.
- **[Antigravity](https://antigravity.google/docs/subagents/)** — Use `invoke_subagent` with the [business-reviewer](../.agents/agents/business-reviewer.md) definition. A new invocation starts fresh. Avoid [conversation forks](https://antigravity.google/docs/fork/). The definition excludes default components, requests only `read_file` and `send_message` and disables [MCP inheritance](https://antigravity.google/docs/build-plugins/#subagents) where supported. In one test the custom reviewer also listed `manage_task` and reported no use of it. Reviewers created with in-session flags alone also listed web, scheduling and image tools. Check the effective tool list on each launch and [verify the boundary](#verify-the-boundary) if any extra tool appears.

### Verify the boundary

1. Check the selected definition, initial context, allowed tools, file access, hooks and connectors. Verify the reviewer starts without earlier discussion. Check separately whether the environment blocks access to transcripts. File reading can expose them even when the shell cannot. Omitting a path or creating a worktree does not enforce isolation.
2. Where available, limit the reviewer to a read-only view of the approved files with no access to prior sessions, shared memory or live services. If the profile is missing or broader than expected, use a clean restricted session or isolated export. Do not silently substitute a general-purpose worker. If a fresh reviewer or required controls cannot be obtained, disclose the gap and leave review open.
3. Record the read-only instruction, observed activity and technical enforcement separately. Compare the reviewed files before and after. An attempted write disqualifies the reviewer even if blocked. Unchanged files alone cannot prove that writes were prevented.

## Maintain compatibility

The two project definitions supply client settings and the entry point to one reviewer role. They apply where the client discovers them. For an authorized connected project, check for an existing definition first. If needed, install only the matching file at the same relative path under that project root, preserve local restrictions and supply the shared guide paths. Check the loaded definition after restarting. Keep policy in the shared guides.

An optional [Agent Skill](https://agentskills.io/) can point to a shared procedure. Since a skill may never activate, keep mandatory instructions in their owning guides. Have [AI Operations](../roles/ai-operations.md) compare [test results](provider-compatibility-test.md) after changes to client versions, startup files, delegation or permissions. Fix shared rules once at the source and retest affected paths.
