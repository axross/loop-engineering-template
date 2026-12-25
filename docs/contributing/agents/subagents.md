---
type: Architecture
title: Subagents
description: Which Claude Code definitions handle investigation, implementation and review, and how missing definitions affect delegation.
---

# Subagents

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

Each definition selects its model explicitly to avoid inheriting the main
session's model and cost. The investigator and implementer use high effort.
The reviewer uses xhigh. The investigator and reviewer deny editing tools and
spawning. The reviewer definition MUST NOT widen that deny-list. The reviewer
needs access to the issue and plan artifacts to check the requested change
and to the sources behind factual claims.
The implementer's local-only delivery boundary is an instruction in its
definition.

## In the CI reviewer

The [CI reviewer](../../operations/review-automation.md#subagents-and-model)
can start subagents, these definitions included. It runs every one on its own
model, whatever model a definition names. They work under the reviewer's tool
rules, and only their prompt keeps them from posting. A definition or project
setting that widens a subagent's permissions therefore counts as a change to the
CI reviewer.

In a Claude CI round only the main session posts. A subagent returns its
findings to it and posts nothing, whatever its definition allows.

## Assigning the reviewer

Follow "Executing a Selected Review Assignment" in the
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
