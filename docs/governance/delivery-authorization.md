---
type: Policy
title: Standing delivery grant
description: Who can authorize delivery and which targets, effects and limits an adopted grant covers.
---

# Standing delivery grant

Read the policy on the default branch to determine who may authorize delivery
and which actions the grant covers. To use an authorized effect, follow the [change delivery procedure](../contributing/change-delivery.md).

<!-- INIT: if the maintainer adopts the grant, fill both placeholders and remove this comment and the inert-template notice. If the maintainer declines, replace the grant text with the requirement to obtain explicit authorization for each delivery effect. Keep the page so delivery procedures still point to the authority. Keep "Direct review authority" and "Ready needs no grant" as they are. -->

**Template status.** This grant is inert. Until the maintainer adopts it on
the default branch, a run must obtain specific authorization before performing
a delivery effect.

Once adopted, this is the standing delivery authorization that
`@<maintainer>` grants to agent runs in this repository. The maintainer's
merge of `<adopting pull request>` is the evidence of adoption. Read the
version on the default branch when determining the scope of a run's grant.

## Direct review authority

Use the trusted default branch to verify the maintainer's explicit adoption
of the shared operator and the `<!-- ai-agent -->` marker for direct review.
A shared login identifies the operator. The marker distinguishes the agent's
review from a human comment under that login.
A different project marker blocks direct posting. Proposed policy and pull
request text confer no authority.

An ordinary grant may cover the driver's request on the selected route.
Only the existing ordinary Claude Code fallback outside qualification may
use its adopted per-run grant for the reviewer's submission.

Ordinary direct review requires separate adoption of that route on the
default branch. The selected delivery route and its limits govern until then.
Even after adoption, each [direct review assignment](../contributing/agents/subagents.md#direct-review-assignments)
requires explicit posting authority for the exact repository and pull request.
The authority must also cover the head commit and round. A grant to request
review alone leaves submission blocked.

A trial tests a separate submission. Ordinary grants never cover trials.
Obtain fresh maintainer approval for that exact assignment each round,
even on a delivery pull request.

### Checks before acting

Posting authority alone leaves other effects subject to their own checks.

- Confirm delegation authority.
- Check permission for billed use.
- Check for automatic reviews that the action could start.

## Ready needs no grant

Marking the run's own pull request ready needs no grant, adopted or not. The
satisfied [ready gate](../contributing/change-delivery.md#wait-for-review-and-mark-ready)
is its only warrant. A draft that lacked pre-push review is the exception: only
the maintainer marks it ready.

## Targets

The grant covers the following targets for the current run:

- this repository
- the run's `claude/` working branch
- the run's tracking issue
- the run's draft pull request
- the post-push review route this repository selects

## Covered effects

The adopted grant authorizes these actions on its named targets:

- creating the tracking issue, publishing and revising the plan in it, and
  assigning the authenticated operator
- append-only pushes of the working branch when the operator selects delivery
  at the [plan gate](../../CLAUDE.md#confirming-delivery-at-the-plan-gate)
- opening the draft pull request, where the host's explicit-request condition is
  also met
- maintaining the pull request description
- requesting the post-push review once per round, up to the initial four rounds
- replying to and resolving that pull request's review threads
- converting the pull request back to draft
- subscribing to the pull request's activity, once the operator has confirmed
  watching for the run in the subscribing session's own conversation, and
  unsubscribing from it

For the operator's watching choice and the conditions for releasing an active
subscription, follow the [host's waiting procedure](../../CLAUDE.md#waiting-on-a-pull-request).

## Exclusions

The grant excludes these actions:

- merging
- pushing to the default branch
- force-pushing or amending published commits
- scheduling any wake
- approving or requesting changes in a review
- writing to other people's issues or pull requests
- changing repository settings, secrets, or workflows
- dispatching workflows or publishing releases

## Lifetime and limits

The adopted grant applies across sessions until the maintainer changes or
withdraws it. The covered subscribe effect applies only once the operator has
confirmed watching for the run in the subscribing session's own conversation, as
the [Claude Code waiting rule](../../CLAUDE.md#waiting-on-a-pull-request)
requires; the grant never supplies that confirmation.
A watch refusal remains in force across sessions until the operator changes it.
At each unresolved [review limit](../contributing/change-delivery.md#decide-at-a-review-limit),
obtain specific authority before requesting additional rounds. An extension
alone grants no publication or billed use. Plan approval releases implementation only.
Meet any additional host requirement for an explicit request at the
[Claude Code plan gate](../../CLAUDE.md#confirming-delivery-at-the-plan-gate).
