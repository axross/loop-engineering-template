---
type: Architecture
title: Subagents
description: How Claude Code and Codex delegate work, what each role returns and which reviewers can post.
---

# Subagents

Claude Code uses the roles below for the project's change loop. After INIT,
contributors can also [delegate tasks to Codex subagents](#codex-subagents)
if the project kept those definitions.

The `goal-driven-development` skill selects checkpoints and review routes. The
`multiagent-orchestration` skill qualifies each assignment and defines which
work to delegate. Claude Code loads this project's definitions from
[.claude/agents/](../../../.claude/agents/). Keep the definitions portable
across adopting repositories by referring to the marker in `AGENTS.md`. The
skills installer and lockfile cover skills only, so an installer refresh does
not update these definitions.

## Role boundaries

Use "Delegation Matrix" in the `multiagent-orchestration` skill and the
[Claude Code request conditions](../../../CLAUDE.md#subagents-before-the-plan-gate).
Match each assignment to its Claude Code definition and check which
fallback the host permits for the same purpose.

| Assignment | Definition | If unavailable |
| --- | --- | --- |
| Read a large payload and return a finding with its location. The investigator returns unresolved judgments to the caller. | [investigator.md](../../../.claude/agents/investigator.md) | The caller reads the material itself. |
| Implement a bounded change and commit locally. The caller handles publication. | [implementer.md](../../../.claude/agents/implementer.md) | Use an eligible generic agent or implement in the main session. |
| Review the plan or the local change, or perform the fallback post-push review. | [reviewer.md](../../../.claude/agents/reviewer.md) | Report the gate unmet if no qualifying independent route remains. The author cannot provide independent review. |

Each Claude Code definition selects its model explicitly to avoid inheriting the main
session's model and cost. The investigator and implementer use high effort.
The reviewer uses xhigh. The investigator and reviewer deny editing tools and
spawning. The reviewer definition MUST NOT widen that deny-list. The reviewer
needs access to the issue and plan artifacts to check the requested change
and to the sources behind factual claims.
The implementer's local-only delivery boundary is an instruction in its
definition.

## Assigning the reviewer

For Claude Code, follow "Executing a Selected Review Assignment" in the
`multiagent-orchestration` skill.
For plan and pre-push reviews, collect the reviewer's report in the main
session. Before assigning a fallback post-push review, the main agent checks
the run's [authorization to publish](../../governance/delivery-authorization.md). The main
agent explicitly requests a posted review and supplies:

- The pull request
- The review round
- The head commit to review
- The author's checkout path

The reviewer posts only for that explicit post-push assignment. If the
working directory is the author's checkout, the reviewer stops without
posting. An unresolved maintainer decision also goes back to the main agent
without a post. Otherwise the reviewer works in its own checkout and submits
exactly one COMMENT-type review on the named pull request.

The [reviewer definition](../../../.claude/agents/reviewer.md) specifies what
the reviewer returns to the main session. After verifying the result, follow
[Claude Code's reviewer instance procedure](../../../CLAUDE.md#reviewer-instances)
to record the round and distinguish stopping an instance from closing it.

## Codex subagents

In a trusted project, Codex reads [project configuration layers](https://learn.chatgpt.com/docs/config-file/config-basic)
from the project root through the directory where you start Codex.
The [Codex CLI 0.180.0 role loader](https://github.com/openai/codex/blob/cc8ab2ea5654c15673ca3095fee461c88429a0c3/codex-rs/agent-roles/src/loader.rs#L46-L110)
checks for duplicate names within each layer and merges roles with the same
name across layers.

Before copying roles, [resolve the names](#resolve-role-names-in-each-layer)
in every project `.codex/` directory, including those in subdirectories.
For each directory where contributors start Codex, check all layers from
the project root through that directory. Reserve every name in the project
when choosing which roles to copy.

Before assigning a role, [resolve the names](#resolve-role-names-in-each-layer)
in the layers on your session's launch path. A role defined only in
`packages/web/.codex/` is available when you start in `packages/web`
and absent when you start at the root.

### Resolve role names in each layer

Check each `[agents.<name>]` entry in the layer's `.codex/config.toml`.
Use the table key unless the entry sets `config_file`. Open the local file
named by `config_file` regardless of extension. See
[how Codex reads a declared role](https://github.com/openai/codex/blob/cc8ab2ea5654c15673ca3095fee461c88429a0c3/codex-rs/agent-roles/src/loader.rs#L147-L164).
The
[role name parser](https://github.com/openai/codex/blob/cc8ab2ea5654c15673ca3095fee461c88429a0c3/codex-rs/agent-roles/src/agent_role_config.rs#L73-L88)
uses the file's trimmed `name` and falls back to the table key when
`name` is missing or blank.

Check every `.toml` file under `.codex/agents/`, including subdirectories
and hidden files, as the [file discovery rules](https://github.com/openai/codex/blob/cc8ab2ea5654c15673ca3095fee461c88429a0c3/codex-rs/agent-roles/src/discovery.rs#L7-L38)
specify. Skip files already counted through `config_file` in that layer.
Use the trimmed `name` in each remaining file.

Stop if any name is unclear or appears twice on the same launch path.

### Delegate after INIT

After INIT, you can use the optional project roles with a Codex client
that supports [custom agents](https://learn.chatgpt.com/docs/agent-configuration/subagents#custom-agents)
and `gpt-6.2-sol`.

Check the role's model and reasoning effort in the project definition.
Ask the parent Codex session to delegate by name only to a role the project defines.
Specify the task and the material to read. For each missing role, use the
[corresponding Claude Code role](#role-boundaries) in Claude Code.

If the project uses the template's `investigator`, ask it to answer a
question and cite the source.

If the project uses the template's `implementer`, ask it to implement an
approved change. Have it verify the change and commit locally.

If the project uses the template's `reviewer`, ask it to check a plan or
diff against its requirements. The reviewer returns findings privately
to the caller.

The parent session controls effective permissions. The template's Codex
investigator and reviewer request `read-only` mode. Their instructions
forbid writes and delegation even when the tools allow both.
Neither may publish.
The caller handles publication under the [delivery policy](../../governance/delivery-authorization.md).
For a posted review, follow the [selected review route](../change-delivery.md#request-post-push-review).
