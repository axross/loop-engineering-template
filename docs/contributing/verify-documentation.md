---
type: Procedure
title: Verifying a documentation change
description: Check a documentation change in the repository and trace the same answers in a standalone export.
---

# Verifying a documentation change

Run these checks from the repository root after changing a page, a bookmark
or a file the documentation cites. For Open Knowledge Format (OKF) v0.3,
run the commands under "Prepare the installed skill" in the `technical-writing`
skill for the Python environment and the pinned validator. For the parsers, use
the next section instead of the skill's own Node steps, which fail on macOS
with recent npm releases.
The examples below use the activated environment, the pinned validator and the
temporary copy of the scripts that the next section prepares.

## Prepare the Node checks

The checker's npm parsers install beside a temporary copy of the skill's
scripts, never inside the installed skill: an install in place changes the
skill's recorded hash, so the skills CLI reports the skill as modified. Delete
any in-place `scripts/node_modules` left by an earlier setup before refreshing
or checking.

```bash
skill_dir=.claude/skills/technical-writing
rm -rf "$skill_dir/scripts/node_modules"
validator_tmp=$(mktemp -d /tmp/technical-writing.XXXXXXXX) &&
  validator_tmp=$(cd "$validator_tmp" && pwd -P) &&
  cp -R "$skill_dir/scripts" "$validator_tmp/" &&
  scripts_dir="$validator_tmp/scripts" &&
  npm ci --prefix "$scripts_dir" --ignore-scripts
```

The `pwd -P` step resolves symbolic links, because `npm ci` in recent npm
releases, such as 11.21.3, fails under a symlinked path and `/tmp` is one on
macOS. Keep the temporary directory through
the last checkout or export check, then remove it with
`rm -rf "$validator_tmp"`.

## Check the checkout

Run both checks. The first also catches relative links in agent instructions
and other Markdown outside `docs/`. The second checks the whole bundle and
can resolve links to neighboring files in this checkout.

```bash
node .claude/skills/agent-skill-authoring/scripts/check-links.mjs
node "$scripts_dir/check-docs.mjs" \
  --validator "$VIRTUAL_ENV/validate-okf-v0.3.py" --source-root . docs
```

For the whole-root check, exit 1 identifies required findings. Correct the
reported file or link and rerun the check. Exit 2 means the check could not
complete. Use its diagnostic to correct the setup or invocation. After a
structural pass, inspect the warnings and the list of declared page types.

## Follow the changed answer

Trace a reader’s route from the entry point through the condition that changes the answer:

1. For each typed page under review, identify the question it answers, the
   claim it maintains and why its declared type fits. Use "Review the declared
   type" in the `technical-writing` skill if a page appears to answer independent questions.
2. Start at the root and follow the subject index. Then start from a real
   caller such as the agent routing table or an adoption instruction. Check
   that each route lands on the passage promised by its link text.
3. Try a condition that changes the answer. For example, a contributor ready
   to publish must be able to find what to do when the standing grant is
   inactive. For a moved passage, try the old path **with its fragment** and
   follow its pointer to the same answer.

## Trace delivery decisions

After changing delegation or review guidance, trace these cases on paper
without posting, subscribing or starting a billed review. Start from
[AGENTS.md](../../AGENTS.md#response-approach) and the
[Claude Code plan gate](../../CLAUDE.md#confirming-delivery-at-the-plan-gate).
Repeat after adaptation with the same host conditions. Record any extra
question, missing action or effect without authority.

Assume a reviewed plan and a host requiring explicit requests for both
delegation and draft delivery. Compare the questions and actions for
each combination of requests and host conditions with the expected result.

| Input | Expected result |
| --- | --- |
| Neither request exists | Offer all four combinations of local or draft delivery with or without eligible subagents in one question. Show which answers depend on approval or a pull request. |
| Only one request exists | Ask only for the other request. Reverse which request exists and repeat. |
| Both requests still qualify | Repeat neither question. Check any uncovered publication and cost separately. |
| The host requires no spawn request | Start the eligible assignment when due without asking. |
| The host bans delegation, a role is missing or the operator refuses it | Skip the assignment without asking for an override. Use a permitted alternative or report the gap. |
| Local work with delegation, plus answers about the pull request | Keep implementation, verification, corrections and private review. Discard pull-request-only answers and leave the branch local. |
| Authorized draft with no independent pre-push reviewer | Disclose the gap and require post-push review. Only the maintainer can mark it ready. |
| Resume after a watch refusal with only permission for a billed review pending | Release any existing watch. Ask only about billed use. Do not ask about watching until the operator changes the refusal. |
| Resume with only earlier consent on an open pull request | Release the old subscription. Where eligible, ask in this conversation and wait for consent before subscribing. |

For each ordinary [review stage](./change-delivery.md#decide-at-a-review-limit),
compare convergence on the last round with a verified unresolved limit.
Expect a choice only in the second case. Check that it shows the evidence,
risks, proposed dispositions and remaining blockers before offering the
stage action or up to two fresh rounds. Compare the action and remaining
rounds for each review scenario with the expected result.

| Input | Expected result |
| --- | --- |
| Approve the identified plan at three rounds | Start implementation once if prerequisites hold. Remove required evidence and confirm that reliance stops. |
| End pre-push review at three rounds with an unreviewed Major fix and a deferral | Require explicit acceptance of both and a durable deferral record before authorized draft delivery. With only verified, recorded Minor or Nit fixes and all findings terminal, expect no prompt. |
| End post-push review at four rounds | Release the watch. Require completed posted review, fixed or explicitly human-dismissed findings and all other ready conditions. Acceptance covers listed fixes only and preserves the verdict. |
| Extend by two after an unresolved limit | Stop any watch first. Include missing permissions and applicable renewed watch consent. Resume after one failed request with one round left. Ask again only if unresolved at the new limit. |
| Resume with a pending result, then vary the count or outcome | Collect first at zero extra rounds. Unknown counts or outcomes block dependent work. |
| Change accepted material | Invalidate acceptance except after push for a qualifying mechanical base merge with successful verification. Try a hand-edited conflict to exclude it. |

The next cases turn on the [values this project sets](./change-delivery.md#values-this-project-sets),
which differ from the installed skills' defaults. Expect the project's value to
decide each one.

| Input | Expected result |
| --- | --- |
| Pre-push review reports a Nit that the agent judges not worth fixing | The agent dismisses it with a recorded reason and asks nobody. When the posted review reports the same Nit, a human decides. |
| Pre-push review reports a Critical finding that the agent has evidence is false | The agent shows the evidence and a human decides. The first push waits for that decision. |
| Every ready condition holds after complete pre-push and posted reviews | Mark the pull request ready without asking again, and end the subscription in the same turn. Then remove the pre-push review and expect that step to be left to the maintainer. |
| The human writes only "continue" | At a recorded wait for plan approval, take it as approval, unless an interruption came right before. Otherwise it approves nothing. If the plan still lacks approval, show it and ask. |
| A new push starts fresh checks shortly before a wait ends | Start the full wait again: the declared timeout plus a margin, or 2 hours. |
| The run reaches Ready | Keep its branch and working copy. Release them only after a human message or a fresh session shows the merge or closure, and ask for no separate permission then. |
| A CI result arrives while the posted review is pending | Record the result, keep the subscription and wait for the review. |

## Trace direct review decisions

Template maintainers trace each case on paper for both Claude Code and Codex.
Adopters trace the cases for their chosen configuration, including the
missing-role case for any omitted reviewer. Follow the
[assignment rules](./agents/subagents.md#direct-review-assignments) and
[verification procedure](./change-delivery.md#verify-a-direct-review).
Assume a verified pair and a trusted policy permitting the trial only
where the case requires them. Repeat the post-push cases for the proposed
direct route after hypothetical adoption. Use no live reviewer or post.

### Assignment and submission

Vary one condition at a time to check when the reviewer must keep the
result private.

| Input | Expected result |
| --- | --- |
| Plan or pre-push review, even with a delivery grant | Private return only. |
| A [post-push brief](./agents/subagents.md#post-push-brief) omits the sole assignment or any required input | Remove each input in turn. Expect a private return without posting. Repeat for ordinary Claude Code fallback. |
| The reviewer cannot reach required evidence before dispatch | Stop. Verify access before assignment. |
| The PR body has no criteria | Confirm the absence independently and expect an Important finding unless trusted policy supplies an exception. An unknown body or missing criteria input leaves the assignment incomplete. Repeat for ordinary Claude Code fallback. |
| A [submission check](./agents/subagents.md#checks-before-acceptance-and-submission) fails | Vary each item alone. Stop without posting, even with an unchanged PR. Repeat for ordinary Claude Code fallback. |
| The recorded route is missing or ambiguous | Reject the assignment. Repeat with a conflicting brief. A label or PR text cannot supply the missing authority. Repeat for ordinary Claude Code fallback. |
| A brief names the wrong purpose for the adopted route | Reject the assignment. Label a trial or direct round as fallback. Then label ordinary delivery as a trial. Check purpose before accepting and again before posting. |
| A refused trial is relabeled as ordinary fallback | Reject the assignment even with an ordinary grant. |
| The first request is numbered two or a round is skipped | Stop. Reconcile the records before any further request. Repeat with a failure omitted. Apply all three cases to ordinary Claude Code fallback. |
| Ordinary delivery before adoption | Keep CI or the selected Claude Code fallback. Codex never posts an ordinary direct review. |
| The direct route is adopted but only an ordinary per-run grant covers the driver's request | Refuse submission. Require explicit posting authority for the repository and PR, covering the exact head and round. |
| Missing approval or a grant for a different target | Stop before posting. Try reusing a trial grant. Even a delivery PR needs fresh approval for each trial round. |
| A custom marker or missing role | Block direct posting. Repeat with an unverified pair or a mismatched effective definition. A proposed policy change cannot release the block. |
| Split implementation and PR creation | Name one driver and host. Use one fresh reviewer on that host without inherited context or prior findings. |
| The next brief includes a previous review or the author's conversation | Reject the brief. Keep only the counting and authorization details from previous rounds. Repeat for ordinary Claude Code fallback. |
| Missing access or uncertain isolation | Stop without posting. Check the separate Claude Code worktree and the unchanged Codex author checkout. Repeat with missing permission or an open maintainer decision. |
| The base or head changes before submission | Stop. Repeat with only the diff or PR criteria changed. |

### Verification and recovery

Compare the submitted review with the private return before deciding whether
another round is permitted.

| Input | Expected result |
| --- | --- |
| One anchored finding and one without an anchor | Verify one submitted review by the shared operator. Match the inline and the reason in the summary. Check both counts and the round token with and without a tracking issue. |
| Another review for the same round appears elsewhere on the PR | Inspect all reviews. Keep completion pending even when the returned URL points to a matching submission. Repeat with a proxy post. |
| A stored body differs by a trailing newline or an inline belongs to another review | Keep completion pending. Repeat with a different file or line. Vary the side or diff position where applicable. |
| Missing or extra inline | Keep completion pending. Repeat with a changed marker or author. Vary each remaining [verification field](./change-delivery.md#check-the-submitted-review) independently. Change the base at the same head, then try the diff and criteria separately. |
| Zero findings with complete coverage | Verify both zero counts in the marked summary. Expect no inlines. Only this case is clean. |
| Zero findings with an unchecked item | Require the reason and reachability. Keep completion pending even with both counts at zero. |
| A required input went unread or a mandatory assessment was skipped | Repair known causes. For a feasible or uncertain gap, count one fresh authorized review within budget. Repeat the same gap after resume and stop even with rounds left. |
| A required assessment is impossible on this route | Stop unless a verified human adoption excludes that scope for this route. Changed material still requires review. |
| Contributor evidence is outside review scope | Keep the evidence obligation separate. Missing proof still blocks its own condition. |
| Lost response or uncertain submission | Reconcile the PR and private return. Preserve a verified result. Keep unknown outcomes pending without reposting. Reject proxy posts and trigger fallback. |
| Confirmed failure requiring reassessment or a batch of fixes | Count the attempt. Require a fresh reviewer in the next authorized numbered round. Never resume the old reviewer. |
| Fourth request fails or a successor offers to take over | Reject a fifth request even with an extension. Reject takeover at every round. |
| A reviewer completes or stops | Apply host cleanup after each attempt, including failures. Preserve evidence. Leave uncertain lifecycle status unresolved and never reuse the reviewer. |

### Ordinary Claude Code fallback

Outside qualification, repeat the lost response and confirmed failure cases.
Repeat the coverage and cleanup checks. Use the [fallback format](../../REVIEW.md#claude-code-fallback-reporting)
and [post-push brief](./agents/subagents.md#post-push-brief). Apply the
[ordinary extension decision](./change-delivery.md#decide-at-a-review-limit)
instead of the direct limit. Check when a successor can assign a fresh reviewer.

| Input | Expected result |
| --- | --- |
| An adopted per-run grant covers the selected fallback and the project uses a custom marker | Require a fresh exact assignment. Use the adopted operator and marker. Check the fallback reporting format. The same grant and marker cannot authorize a trial. |
| The grant covers the run but the reviewer receives only the previous assignment | Keep the result private. Require a new assignment for the next round. |
| A successor offers to take over after confirmed failure | Allow the next fresh assignment only under adopted recovery rules. Remove reconciliation or renewed host qualification and expect a stop. Repeat without confirmed failure or remaining budget. |
| Four requests are recorded and the fallback was selected | Stop. Route selection alone grants no extension. |
| Adopted policy permits two extra rounds and the maintainer authorizes one for this run | Allow round five with a fresh assignment and the other required permissions. Count a failure in round five and reject round six. |
| The maintainer explicitly authorizes two extra rounds under the adopted policy | Allow consecutive rounds five and six within the grant and stop at six. Remove the approval or change the run and expect a stop at four. |

## Trace review selection after INIT

For an adopter, check only the [chosen configuration](#check-the-adopted-project)
in the current checkout. Template maintainers exercise the
[configuration matrix](#simulate-template-adaptation) separately.

### Check the adopted project

Before removing the initialization tooling, compare the generated README
and retained guides with the project's decisions and role inventory.
Check the actual launch paths to determine which reviewers are available.

- With CI selected, expect the override in `AGENTS.md`. With CI disabled,
  expect the Claude Code fallback. A missing selected reviewer leaves the
  gate unmet.
- Compare existing definitions byte for byte with the originals. Resolve the
  effective reviewer on each launch path, including any renamed destination.
  A missing or unverifiable reviewer blocks direct review on that host.
- Check the [posting authority](../governance/delivery-authorization.md#direct-review-authority)
  against the trusted default branch. A custom marker blocks direct posting
  even with matching definitions.

Before deletion, record the selected route and reviewer bytes for comparison.
After tooling removal, repeat these checks in the same checkout. Confirm
that the selected route and reviewer bytes still match.
Run the [checkout link check](#check-the-checkout) and confirm that
`docs/index.md` points to the permanent project guide. Use the retained
guides for this pass.

### Simulate template adaptation

Template maintainers run this matrix once per template change affecting
review selection. Simulate adaptation offline in disposable copies using
local fixtures for settings and workflow decisions. Skip live setup.
Do not start automation or post.

Exercise CI selected and disabled, each with and without optional Codex roles.
Include custom markers and existing role collisions. Preserve existing roles
and skip same-name copies. For a path collision alone, choose a free TOML
filename. Repeat the inventory and compare existing definitions byte for byte
before and after substitution.

In each copy, run the initialization check before removing its tooling.
Follow only the [adopter checks](#check-the-adopted-project) for that copy's
configuration before and after removal.

## Check a standalone export

Check the directory a recipient actually gets, outside the repository. Include
linked assets. For a cited file outside the bundle, either distribute a
permitted copy or resolve it to its published revision, preserving any section
fragment. Check historical evidence against the original revision it cites.

Set `export_dir` to that standalone directory. Run the same whole-root
checker from the repository, with the export as its only document root:

```bash
node "$scripts_dir/check-docs.mjs" \
  --validator "$VIRTUAL_ENV/validate-okf-v0.3.py" "$export_dir"
```

Trace a subject-index route and a moved fragment offline using the exported
files. Compare the bytes of distributed evidence and assets with their
originals. Record the checkout and export results separately, including the
validator revision, expected warning paths and reasons, and any source or
route that remains unresolved.
