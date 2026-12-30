---
type: Procedure
title: Deliver a change
description: Take an approved change from its working branch through review to a ready pull request, with the review terms, the change-loop values this project sets and the authorized-draft exception.
---

# Deliver a change

Use this procedure when contributing a code or documentation change through
Claude Code. For a separately authorized trial on either host, follow the
[direct assignment](./agents/subagents.md#direct-review-assignments) and
[verification procedure](#verify-a-direct-review). Before publishing, check
which effects the run's [delivery authorization](../governance/delivery-authorization.md)
covers.
Independent reviewers apply [the repository's review policy](../../REVIEW.md).

This page is not a change loop of its own. The installed `goal-driven-development`
skill stays in force and owns the stages. Only the
[values below](#values-this-project-sets) replace its defaults.

## Review terms

A change can meet three reviews. Each uses a fresh reviewer that did not write
the material and was neither forked from the author's conversation nor resumed
from an earlier one. They differ in what they check and when:

- **Plan review** checks each deliverable that comes before approval: an investigation's conclusions, a plan or a set of design options. It happens before anyone relies on the deliverable.
- **Pre-push review** checks the first implementation, after it is verified and before the first push. Each round uses a new reviewer. The findings return privately to the agent driving the change. A fix made after the pull request exists goes to post-push review instead.
- **Post-push review** checks the pull request after it opens. The reviewer is not given the pre-push findings and posts its own result, which is the evidence that the review is complete. The change-loop skill calls it PR review or posted review. Ready depends on it. If the selected route is unavailable, no other route replaces it and the review stays unmet.

## Values this project sets

The project sets these values so that refreshing or replacing an installed skill
does not change how a change is planned, reviewed and delivered:

| Subject | Value |
| --- | --- |
| Review rounds | 3 for each plan deliverable, 3 before the first push and 4 after the pull request opens. At an ordinary limit, the human can grant up to 2 more. [Direct review](#verify-a-direct-review) and its trials stop at 4, including failed requests, without extension. |
| Minor or Nit fix when pre-push review is at its limit | Once the fix is verified and recorded, the review finishes without another round. |
| Dismissing a pre-push finding | The agent driving the change may dismiss a Minor or Nit finding with a recorded reason. A human decides for a Critical or Major one. |
| Dismissing a posted finding | A human decides, whatever its severity. |
| Rejecting a pre-push or posted finding as false | Counts as dismissing it, so the same people decide. |
| Deferred pre-push finding | The full record goes on the tracking issue, and the pull request says only that a record exists. The finding holds back Ready only when the posted review raises it. |
| Merge of the base branch that is clean or only regenerates files | Needs verification, not another review round. |
| Warrant for Ready | The satisfied [ready gate](#wait-for-review-and-mark-ready) alone. Only the maintainer marks ready a draft that [lacked pre-push review](#when-pre-push-review-cannot-run). |
| Plan approval at the review limit | Approving the exact plan with its listed risks settles plan approval, in one decision. |
| Risk accepted at a review limit | Covers the disclosed revision only, and a changed target voids it. The one exception is after the first push: a base merge that needs verification alone keeps the acceptance once that verification passes. |
| Bare continuation, such as "continue" | Approves the plan only at a recorded wait for plan approval, and not right after an interruption. |
| Wait for a result with no declared timeout | 2 hours. |
| Reset of a wait, with or without a declared timeout | When a new result arrives, or when a new push starts fresh checks. |
| Scheduled check-in | Only when no event route exists for the result and an explicit grant permits it for that target. It stays within the wait and is cancelled at every stop that ends a subscription. |
| End of a pull request subscription | At Ready, at a review limit, at the end of the wait, or at the end of a run that cannot reach Ready. |
| Tracking issue | Exists before planning or editing and holds the plan. A private plan file does not count. |
| Plan format | The section order below, the designation `(verified out of tree: <where the evidence will be published>)` appended to a criterion that the diff cannot show, and an identity taken from the first section through Open questions. |
| Visual options | 2 to 4 in each round, with a low-fidelity round before a high-fidelity one. |
| Release of a run's branch, working copy, processes, port forwards and installs | Only after a human message or a fresh session shows that the change is merged or closed. It needs no separate permission, but it does not cover writing to the merged or closed pull request. |

A plan has these sections in this order:

1. Summary
2. Todo
3. Background, with Assumptions
4. Goals and Non-goals
5. Functional requirements, with UI design, System design and Alternatives considered, where they apply
6. Non-functional requirements, where they apply
7. Acceptance criteria
8. Verification strategy
9. Open questions

## Start a change

Describe the change to Claude Code to start the loop. Record the plan on the
tracking issue. Obtain qualifying [plan review](#review-terms) before seeking
ordinary approval of the current plan. At an unresolved limit, use the
[stage decision](#decide-at-a-review-limit). Missing required review evidence
still blocks dependent work. Follow the
[Claude Code plan gate](../../CLAUDE.md#confirming-delivery-at-the-plan-gate)
for the operator's separate delivery, delegation and watching choices. Keeping
the branch local leaves approved implementation and corrections due. Verify the
work and obtain private pre-push review even when publication waits.

Work on a `claude/`-prefixed branch. Never push to the default branch.
The [hourly audit](../operations/branch-audit.md) uses the prefix to detect
a pushed change that has no open pull request.

## Decide at a review limit

For a direct review or trial, follow the [direct review limit](#verify-a-direct-review).
The extension procedure below applies to ordinary delivery.

Use the round count and the run's records, as "Count requests, preserve
decisions" in the `goal-driven-development` skill says, to distinguish an
unresolved limit from a pending result or missing evidence. At each verified
limit without convergence,
[release the watch](../../CLAUDE.md#waiting-on-a-pull-request) and present
through `AskUserQuestion` the decision that "Ask about a specific consequence"
in the same skill describes. Include the prescribed evidence and missing
permissions in the applicable options. Keep a local-only decision or watch
refusal in force.

For each ordinary review stage, pair the extension option with the corresponding
action in the table.

| Stage | Action for this project |
| --- | --- |
| Plan review | Approving the exact issue plan with its listed risks, unreviewed fixes included, settles the approval question at the Claude Code gate. This replaces the separate question about risk under "Ask about a specific consequence". Ask only for the other remaining decisions. |
| Pre-push review | For draft delivery, identify the branch and obtain acceptance of unreviewed fixes and [named deferrals](#handle-a-pre-push-finding). |
| Post-push review | Apply the [ready gate](#wait-for-review-and-mark-ready) to the draft. The authorized-draft exception still reserves this transition for the maintainer. |

## When pre-push review cannot run

Pre-push review is required before the first push. Without qualifying
completion evidence, the gate remains unmet. If the reviewer is unavailable or
the operator declines the required subagent, a draft with this gap disclosed is
still possible. This project permits that authorized-draft exception only if the
operator authorized publication at the plan gate. When the exception applies,
follow these steps:

1. Record the unmet pre-push gate under risks in the draft pull request.
2. Request the selected post-push review if available and authorized. The CI
   reviewer can run without a subagent. Address its findings in the main
   session. If the selected fallback reviewer needs an unavailable subagent,
   report the post-push gate unmet too.
3. Leave the pull request in draft. Only the maintainer can mark it ready under
   this exception.

## Handle a pre-push finding

Give every finding one outcome before the first push: fixed, dismissed or
deferred. The [values](#values-this-project-sets) say who can dismiss it and
how many rounds there are, and only a human at the limit can defer it. Use them
to decide whether the operator needs to make a [limit decision](#decide-at-a-review-limit).

Explain that deferring a finding records it on the tracking issue.
If the human chooses deferral and authorizes the issue write, post a comment
beginning with the project's agent-comment marker. Title it “Deferred pre-push findings” and
include the fields under "Deferral for draft delivery" in the
`goal-driven-development` skill.

In the pull request body, state only that a record exists on the tracking
issue. Omit the link and the contents, and post the finding nowhere else on the
pull request. If the issue write lacks permission or fails, retain
the ledger in the permitted internal handoff and report delivery incomplete.

## Request post-push review

After opening the authorized draft, check the route selected in
[AGENTS.md](../../AGENTS.md). The override selects the continuous integration
(CI) reviewer. Without the override, use the Claude Code fallback reviewer, a fresh
subagent that posts its own review, as "Fallback Child Assignment" in the
`multiagent-orchestration` skill describes. If the standing grant is inert or
excludes the request, obtain specific authorization before posting. Check billed
use separately. A declined or blocked route leaves the draft with post-push
review unmet. Never switch routes to bypass that decision.

For ordinary Claude Code fallback review, use a fresh
[post-push brief](./agents/subagents.md#post-push-brief) each round. A
successor may assign the next fresh reviewer only if the adopted recovery
rules permit it. Confirm failure and reconcile the prior round. Qualify the
host again before reassigning within the applicable limit.

For post-push reviewer subagents, number requests consecutively from one
and count failures. Check the recorded rounds before dispatch. Only the existing
ordinary Claude Code fallback outside qualification can exceed four.
Require adopted policy permitting the extension and explicit maintainer
authorization for a bounded number of extra rounds for this run. Check
the [ordinary limit decision](#decide-at-a-review-limit) and the remaining
budget. Route selection alone grants no extension.

For the CI route, [record the target and criteria](../operations/review-automation.md#verify-a-posted-review)
before requesting review of an open PR targeting the default branch.
Post the configured review trigger phrase in one top-level
pull request comment. Reserve the literal phrase for that request because the
workflow matches it anywhere in a comment body. The trigger comment only starts
the round: review scope belongs in `REVIEW.md`, and any other text in the
comment is reviewed content. A re-request uses the same trigger, and naming
files in the comment covers nothing. If no review arrives, the run
MUST [check the CI reviewer setup](../operations/review-automation.md#diagnose-a-missing-review)
before interpreting its silence.

## Verify a direct review

For a [direct assignment](./agents/subagents.md#direct-review-assignments),
the driver records the assignment privately and counts each request before
dispatch, including failed requests. Stop at four requests without extension
to bound repeated attempts. A successor may never take over a trial or direct
round.

### Check the submitted review

Follow "Verify New Review Publication" in `github-operation`. Use separate
permitted reads for the PR and the submitted review. Read the review's
comments independently. Keep completion pending for any mismatch or
missing evidence. Preserve verified results.

1. Read all reviews on the PR and check for duplicates. Open the review
   at the URL in the private return. Confirm that exactly one review
   belongs to the round and that the shared operator submitted it in
   `COMMENTED` state.
2. Match the private return to the assignment. Verify the reviewed commit
   separately from the current head. Compare both records with the current
   base and head, then check the diff and PR body criteria. A matching head
   alone cannot establish that the other inputs stayed current.
3. Independently read the stored summary and each inline body. Compare
   each full body byte for byte with the intended text in the private
   return. Check the [required reporting fields](../../REVIEW.md#direct-review-reporting)
   against the assignment and return.
4. Verify each inline's author and membership in that review. Match the
   intended anchor to the stored file path. Check the line and side or the
   diff position. Account for every finding.
5. Match the reported scope and gaps to the required coverage. Incomplete
   coverage keeps completion pending.

### Handle missing coverage

Classify each omission and follow the recovery rules under "When the result
comes back" in `goal-driven-development`. Record the reason and keep
incomplete review pending.

When those rules allow one fresh review for a required gap, count the
request against the four-round limit. If the same gap recurs, stop even
after resuming with rounds left.

### Recover a round

If a response is lost or submission is uncertain, reconcile the PR and
private return before deciding what happened. Leave unknown outcomes pending.
Never repost or submit by proxy. Do not approve or fall back to a trigger.
Apply "Review Session and Thread Cleanup" in
`multiagent-orchestration` after every attempt, including failures.

After a confirmed failure requiring another assessment or a batch of fixes,
the original driver uses a fresh reviewer in the next authorized numbered
round only if the coverage rules permit it. Check the
[posting authority](../governance/delivery-authorization.md#direct-review-authority)
again. A trial cannot satisfy the ordinary review gate.

## Wait for review and mark ready

For CI, [verify the posted review](../operations/review-automation.md#verify-a-posted-review)
before counting it as complete. Keep every finding for disposition even if
the review remains incomplete.

Use [Claude Code's waiting procedure](../../CLAUDE.md#waiting-on-a-pull-request)
while CI and review are outstanding. The [values](#values-this-project-sets) say
how long the wait lasts, what restarts it and when the subscription ends. Apply
the ready gate, the list under "Is the delivered change ready?" in the
`goal-driven-development` skill, before marking the pull request ready. Require
a completed posted review of the underlying change. Every finding must be fixed
or explicitly dismissed by an authorized human. Later fixes need fresh review or
explicit acceptance at the limit. All other ready conditions still apply,
including required coverage and verification. If pre-push review was
unavailable, the [authorized-draft exception](#when-pre-push-review-cannot-run)
still applies. A successful delivery run ends at ready. Only the maintainer
merges.

If the run ends without reaching ready, as under the
[authorized-draft exception](#when-pre-push-review-cannot-run) or after the
post-push route was declined, unsubscribe from the pull request's activity in
the same turn as the report that ends the run, if the run subscribed.

In each phase or completion report, including a stopped or refused path,
the driver identifies the status and evidence of all three reviews as "Phase and
completion reports" in the `goal-driven-development` skill sets out.
