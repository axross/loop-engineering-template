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

For each [review stage](./change-delivery.md#decide-at-a-review-limit),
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
| Direct review with two authorized extra rounds | Count a confirmed failure on request five of six. Expect one round left. If the fifth result is pending, block the next request until reconciliation. |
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

Trace the [assignment](./agents/subagents.md#direct-review-assignments)
and [verification](./change-delivery.md#verify-a-direct-review) on paper for
both hosts. Use the verified reviewer pair and the proposed workflow.
Use each case to decide whether posting may proceed and whether the result
satisfies the review gate. No live submission is needed.

### Migration PR

Follow the [assignment sequence](./agents/subagents.md#direct-review-assignments).
Check for automatic reviews before any action that could start one.
Only the main agent starts a fresh peer reviewer on the same host after
opening the PR. Request no CI review or comment trigger.
Keep the PR in draft if independent submission is unavailable.

### Assignment and authority

Plan and pre-push findings stay private even with a delivery grant.
For authorized post-push review, check the [brief](./agents/subagents.md#post-push-brief)
against the PR and current head. Include the criteria. Exclude author
context and previous verdicts.

Stop without posting if the role or authority is missing. Require access
and isolation. Check the separate Claude Code worktree and unchanged Codex
author checkout. Even with identical file bytes, block posting for a
conflicting or unresolved override. Repeat with unavailable evidence of
the effective instructions.

Check the trusted default branch. Block direct posting for a custom marker
or proposed authority alone. Recheck the PR before submission and stop if
the target changed.

### Submission and recovery

Expect one marked advisory COMMENT from the reviewer with inline findings
where possible. Check the [private report](./agents/subagents.md#private-review-report).
The main agent [verifies the submitted review](./change-delivery.md#verify-a-direct-review)
on the PR against the current change and criteria.

A private result leaves the gate unmet. Repeat with a stale head or missing
coverage. Apply coverage recovery and stop if the same required gap recurs.
For uncertain delivery, check GitHub before retrying. Preserve verified
results and leave unknown outcomes pending.

After a confirmed failure, apply the review budget and any explicit
extension. Use a fresh reviewer when needed. For a fix shorter than its
brief, check the project's delegation rule. Where the exception applies,
expect an implementer to edit and the main agent to verify the result.

### Ordinary delivery

Before adoption, keep CI or the selected Claude Code fallback. Codex direct
posting stays unavailable. For ordinary fallback with an adopted custom
marker, check the grant and fresh assignment. Expect that marker and the
[fallback format](../../REVIEW.md#claude-code-fallback-reporting).
Verify every field of the [private report](./agents/subagents.md#private-review-report).
Follow adopted recovery rules.

Check that covered actions use existing authority. The proposed route uses
the review, its URL and reviewed commit as evidence. Apply existing publication
verification and review accounting without extra migration requirements.

## Trace review selection after INIT

For an adopter, check only the [chosen configuration](#check-the-adopted-project)
in the current checkout. Template maintainers exercise the
[configuration matrix](#simulate-template-adaptation) separately.

### Check the adopted project

Before removing the initialization tooling, compare the generated README
and retained guides with the project's decisions and role inventory.
Use the checks below to determine which route applies and whether each
launch path supports direct posting.

- With CI selected, expect the override in `AGENTS.md`. With CI disabled,
  expect the Claude Code fallback. A missing selected reviewer leaves the
  gate unmet.
- Compare existing definitions byte for byte with the originals. Include
  renamed destinations. On each launch path, [verify the loaded reviewer and its instructions](./agents/subagents.md#verify-the-reviewer-pair)
  against the approved definition. Block direct posting on missing evidence
  or unresolved overrides.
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
