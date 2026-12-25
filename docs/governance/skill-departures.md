---
type: SkillRegister
title: Skill departures
description: Approved local deviations, gaps in the installed skills, and the conditions for reassessing each entry.
---

# Skill departures

Reviewers use this register to decide whether a departure from an installed
rule has an accepted local resolution. A deviation records a deliberate
collision with an installed rule. A gap records an uncovered concern the
project has encountered. A departure that no Active entry lists is a review
finding.

The `agent-skill-management` skill
owns verification against the installed text and the process for proposing an
upstream correction. Publishing a proposal requires the human's go-ahead.

For the installed revisions and the steps to refresh them, see the
[skill installation procedure](../contributing/agents/install-skills.md).

## The Register

An entry records a decision the human accepted, with its reason. A hypothetical
or anticipated collision MUST NOT be entered: a deviation is recorded when it is
accepted, not when it is expected.

<!-- INIT: every entry below ships with the template and is real, not an
example. Delete the four Resolved Claude Code entries, the combined plan-gate
confirmation, the explicit request asked again, watching conditioned on the
human's confirmation, and reviewer instances that cannot be closed or checked,
together with their bookmark lines in `docs/operations/agent-skills.md`: the
installed skills no longer conflict with the behavior they record, and an
adopter has no history of them to keep. The `CLAUDE.md` plan gate
keeps the watching entry's reassess trigger, the host documenting the
subscribe tool's usage condition; when deleting the entry, drop only that
sentence pointing to it. Update any other reader of a deleted entry. For the five Claude CI entries, obtain your
maintainer's own decisions and replace the template evidence, including the
PR #103 example. The reviewer setup in docs/operations/review-automation.md
says what to do when your maintainer declines one. Remove inapplicable entries
and align REVIEW.md and the workflow. Replace each
remaining entry's adoption locator with the pull request in which your
maintainer adopted it. For the relative-link entry, your maintainer can
instead decline it: then follow the relative-link note in INIT.md Step 4a. Keep the `application-security` gap while the project
has authentication and the gap is still open at the installed commit. Keep the
index of Active entries in step with the entries below it. Do not seed the
section with anything else; a register holding only the entries that still apply
is the correct state. -->

Every departure entry names the installed rule by its heading path and the
commit it was checked at, a concrete counterexample, what this project does
instead, why, the scope, the human act that adopted it, when to reassess it, and
its status. A gap entry names the uncovered concern, its scope, its adoption,
when to reassess it, and its status, since there is no installed rule to cite.
An entry does not quote the skill: the installed text changes with each refresh,
and a quotation would go stale the moment it did. An agent-authored comment is
not adoption evidence.

An entry's status is Active while its adoption, scope and assumptions still
hold, and Resolved once the conflict is fixed, withdrawn or expired.

### Index of Active entries

These entries are in force. A Resolved entry stays in place below, with its
status changed, and leaves this index.

- [Deviation — Claude CI reads the full diff and necessary context](#deviation--claude-ci-reads-the-full-diff-and-necessary-context)
- [Deviation — the CI reviewer runs with the Claude App token](#deviation--the-ci-reviewer-runs-with-the-claude-app-token)
- [Deviation — Claude CI reads prepared diffs](#deviation--claude-ci-reads-prepared-diffs)
- [Deviation — Claude CI takes unlisted files from the checkout](#deviation--claude-ci-takes-unlisted-files-from-the-checkout)
- [Deviation — Claude CI divides a review among subagents](#deviation--claude-ci-divides-a-review-among-subagents)
- [Deviation — links between repository files stay relative](#deviation--links-between-repository-files-stay-relative)
- [Gap — `application-security` is silent on authentication lockout and session-cookie ownership](#gap--application-security-is-silent-on-authentication-lockout-and-session-cookie-ownership)

### Deviation — combined plan-gate confirmation

- **Installed rule:** `professional-behavior` › Asking the Human › Decisions in
  One Prompt, checked at b59906a.
- **Counterexample:** the plan-gate confirmation puts plan approval, delivery of
  the draft pull request, the post-push review route, and watching in one
  prompt. The answer "neither" to the delivery question makes the route and
  watching inapplicable, so one answer changes what the others mean.
- **What this project did before `661af6a`:** the [Claude Code plan-gate confirmation](../../CLAUDE.md#confirming-delivery-at-the-plan-gate) asked
  all four in one `AskUserQuestion` call of at most four questions.
- **Why:** the host conditions pull request creation and subagent spawning on
  the user's explicit request, and the plan-approval exchange is where the human
  is already answering. The maintainer approved combining them rather than
  asking again after approval. The entry was permanent because the confirmation
  travels with the canonical `CLAUDE.md`.
- **Scope:** the plan-gate confirmation only. Every other decision a run puts to
  the human followed the installed rule, in dependency order.
- **Adopted by:** the maintainer merged [PR #79](https://github.com/axross/claude-loop-template/pull/79)
  and the revised entry in [PR #80](https://github.com/axross/claude-loop-template/pull/80).
- **Reassess when:** the installed section changes, or `CLAUDE.md` changes the
  confirmation's questions.
- **Status:** Resolved at `661af6a`. `professional-behavior` › Asking the Human ›
  Decisions in One Prompt now permits a project to adopt a conditional prompt
  for a particular decision.
- **Resolution note:** [Confirming Delivery at the Plan Gate](../../CLAUDE.md#confirming-delivery-at-the-plan-gate)
  in `CLAUDE.md` now carries the behavior as an adopted conditional prompt. This
  entry's body records the behavior superseded at `661af6a`.

### Deviation — the explicit request is asked again, not carried forward

- **Installed rule:** `loop-engineering` › Run State and Reporting › Scoped
  Operation Grants, checked at b59906a; it keeps host permission prompts and
  tool usage conditions as boundaries, as does `loop-engineering` › Phase
  Progression › Injected Instructions and Gates.
- **Counterexample:** in each of three cases the installed rule carries the
  matching grant forward and asks only for an absent or expanded effect. The
  human confirmed delivery and the plan is then revised. A fresh session resumes
  the run with the confirmation recorded in run state. The human granted a
  subagent spawn needed before the plan gate, and the roles after the gate need
  the same kind of spawn.
- **What this project did before `661af6a`:** where the host conditions pull
  request creation or a subagent spawn on the user's explicit request, the run
  asked it again in three cases: with every revised plan; once, before any
  further change, in a fresh session whose own conversation lacked the
  confirmation; and, for a subagent needed before the plan gate, once at that
  first need and again at the plan gate for the roles after it.
- **Why:** the host decides what counts as the user's explicit request, and it
  judged that in the current conversation, so a recorded answer could not stand
  in for it. The installed section itself keeps that host boundary above any
  grant. An unobtained request leaves the gate it serves reported unmet.
- **Scope:** operations the host conditions on the user's explicit request, that
  is, opening the pull request and spawning a subagent. Every other effect a
  valid grant covers was carried forward as installed.
- **Adopted by:** the maintainer merged [PR #79](https://github.com/axross/claude-loop-template/pull/79)
  and the revised entry in [PR #80](https://github.com/axross/claude-loop-template/pull/80).
- **Reassess when:** the installed section changes, or the host changes what it
  accepts as the user's explicit request.
- **Status:** Resolved at `661af6a`. `loop-engineering` › Run State and
  Reporting › Scoped Operation Grants carries a matching grant forward and asks
  only for an absent or expanded effect, and Phase Progression › Injected
  Instructions and Gates has the plan gate ask only for the foreseeable need the
  selected route still requires. `loop-engineering` › Resuming and Handoff ›
  Reconstructing State obtains again, in the new session, a request the host
  conditions on an explicit request there, and this project asks no more than
  that for the host-conditioned effects; [the watching entry](#deviation--watching-conditioned-on-the-humans-confirmation)
  covers watching.
- **Resolution note:** [Confirming Delivery at the Plan Gate](../../CLAUDE.md#confirming-delivery-at-the-plan-gate)
  and [Subagents Before the Plan Gate](../../CLAUDE.md#subagents-before-the-plan-gate)
  in `CLAUDE.md` now carry the behavior, with a revised plan re-asking only an
  absent or expanded effect. This entry's body records the behavior superseded
  at `661af6a`.

### Deviation — watching conditioned on the human's confirmation

- **Installed rule:** `loop-engineering` › Post-Push Review and Readiness ›
  Waiting Bound, checked at b59906a, which requires using a subscription route
  when one exists.
- **Counterexample:** the human declines watching at the plan gate while the
  host's pull request activity subscription exists. At the commit checked above,
  the installed rule required subscribing; this project did not.
- **What this project did before `661af6a`:** the run subscribed only when
  watching was confirmed. When it was declined, each CI or review result became
  a human wait and nothing was scheduled in its place. The [Claude Code waiting rule](../../CLAUDE.md#waiting-on-a-pull-request) carried the exception.
- **Why:** the maintainer's policy makes watching a question put to the human at
  the plan gate, as part of the explicit requests the run collects there.
- **Scope:** the pull request activity subscription. Once watching was
  confirmed, the installed waiting rule applied as installed, including its ban
  on a scheduled check-in beside a subscription.
- **Adopted by:** the maintainer merged [PR #80](https://github.com/axross/claude-loop-template/pull/80).
- **Reassess when:** the installed section changes, `CLAUDE.md` changes the
  watching question, or the host documents the subscribe tool's usage
  condition.
- **Status:** Resolved at `661af6a`. `loop-engineering` › Post-Push Review and
  Readiness › Waiting Bound now uses the subscription route when available and
  permitted, keeps it off when the human declines, and requires the human's
  consent for the run where project guidance requires it.
- **Resolution note:** [Confirming Delivery at the Plan Gate](../../CLAUDE.md#confirming-delivery-at-the-plan-gate)
  and [Waiting on a Pull Request](../../CLAUDE.md#waiting-on-a-pull-request) in
  `CLAUDE.md` now carry the behavior. This entry's body records the behavior
  superseded at `661af6a`. Reassessed at `3eac48d` when `CLAUDE.md` changed the
  watching question: a fresh session asks watching again in the
  subscribing session's own conversation where the answer could take effect,
  because the subscribe tool's usage condition could not be read and is not
  known to accept an earlier conversation's answer. As of 2026-12-08 no official
  documentation of that condition was found. The re-ask rests on installed
  rules: `loop-engineering` › Run State and Reporting › Scoped Operation Grants
  keeps a tool's own usage conditions as boundaries that no grant overrides, and
  Resuming and Handoff › Reconstructing State, read as covering an unread
  condition, treats missing evidence as unknown. Post-Push Review and Readiness
  › Waiting Bound makes the consent that project guidance requires a condition
  separate from any grant, applying even with a verified standing grant, so
  asking for it is not re-asking an effect a valid grant covers. [Issue #106](https://github.com/axross/claude-loop-template/issues/106)
  originally required asking again after a decline. The change tracked in
  [issue #114](https://github.com/axross/claude-loop-template/issues/114)
  supersedes that choice on merge. Under this project’s revised prompt, a refusal persists across
  sessions until the operator changes it. A new subscription still requires
  affirmative consent in the subscribing conversation.
  Waiting Bound leaves requiring that consent to project guidance, so the entry
  stays Resolved.

### Deviation — reviewer instances that cannot be closed or checked

Until `661af6a`, the Claude Code reviewer procedure followed this recorded
exception. It now follows the [installed rule](../../CLAUDE.md#reviewer-instances):

- **Installed rule:** `loop-engineering` › Selecting Review Workflows › Review
  Session and Thread Cleanup, checked at b59906a.
- **Counterexample:** at the commit checked above, the installed rule had the
  run retain each review child's checkable identity and close the child after
  its result was verified, with a concrete host-specific handoff when it could
  not. Three cases left the run no way to do either. A finished reviewer in a
  local session only has its row cleared from the task list, and the
  documentation does not say that makes it non-resumable. For a reviewer in a
  cloud session the documentation describes no step that ends it: archiving
  only removes the session from the list, and a reopened expired environment can
  resume the subagents it reports as resumable. A plan-review or pre-push
  reviewer posts nothing, so its identity is a label. The agent id that could
  stand for it is marked as not for user-facing text in the cloud host's Agent
  tool results, so in cloud sessions it cannot be recorded; in other sessions
  not recording it is the project's choice, given under Why.
- **What this project did before `661af6a`:** the run never messaged or resumed
  a reviewer instance, and recorded each one by role, round, reviewed commit, end
  and closure status and, for a fallback post-push reviewer, the locator of its
  posted review. It stopped a reviewer that was still running at a stop with
  `TaskStop`, without waiting on the human, in every session type. It reported
  each instance it could not close as unclosed, naming it by that record, and
  still completed and could mark the pull request ready.
- **Why:** the documentation describes no step that closes a finished reviewer,
  so a handoff with a concrete step cannot be written. Two further choices carry
  their own grounds:
  - **The agent id.** The marking is observed only in cloud sessions, in the
    cloud host's Agent tool results; the
    [documentation](https://code.claude.com/docs/en/sub-agents#resume-subagents) lets a user ask
    Claude for the id. The project still records no id in any session type,
    because run state is posted in issue comments readable by anyone who can read
    the repository, because the installed rule distinguishes a durable identity
    from a transient worker handle and Claude Code keeps a subagent's transcript
    and resumption within its own session, and because no step the run takes
    needs it recorded, `TaskStop` using the handle the spawn returned, which is
    also why it is not quoted to the human.
  - **`x` in `/tasks`.** Checked on 2026-12-01 against
    [the subagent documentation](https://code.claude.com/docs/en/sub-agents#resume-subagents):
    `x` in `/tasks` is a documented step that stops a running subagent, after
    which Claude's messages to it are refused, though it is not documented as
    ending the instance. The maintainer chose a non-waiting `TaskStop` in every session type
    instead, and after `TaskStop`, `x` has no documented effect on
    resumability.
- **Scope:** reviewer subagents on Claude Code. The section's other limbs
  applied: the run verified the posted result, recorded the round, the locator
  and the closure status, and asked for cleanup permission where a permission
  boundary prevented closure.
- **Adopted by:** the maintainer merged [PR #84](https://github.com/axross/claude-loop-template/pull/84),
  closing [issue #83](https://github.com/axross/claude-loop-template/issues/83);
  revised in [PR #99](https://github.com/axross/claude-loop-template/pull/99).
- **Reassess when:** the host documents a step that closes or ends a reviewer
  instance, including a stopped or finished one, or a checkable identity for
  one, the project chooses `x` over `TaskStop`, or the installed section
  changes.
- **Status:** Resolved at `661af6a`. `loop-engineering` › Selecting Review
  Workflows › Review Session and Thread Cleanup now states the limb for a host
  that documents no close operation for the child: record the observed status
  and the documentation locator, leave the child unused, and complete cleanup
  for the round without claiming closure.
- **Resolution note:** [Reviewer Instances](../../CLAUDE.md#reviewer-instances)
  in `CLAUDE.md` now carries that limb. This entry's body records the behavior
  superseded at `661af6a`.

### Deviation — Claude CI reads the full diff and necessary context

- **Installed rule:** `code-review` › Review Scoping › Reading Surrounding
  Context, checked at a21105e. It still asks for the full file around each
  changed hunk.
- **Counterexample:** a one-line change to one function in a large module
  would also require reading every unrelated function in that file.
- **Local rule:** follow [Claude CI scope](../../REVIEW.md#adopted-review-arrangements).
  Read the entire diff and all required context. Unrelated unchanged lines
  are optional even in a changed file.
- **Why:** focus the bounded review on evidence needed to assess the change.
- **Scope:** only the Claude CI workflow. All other routes retain full reads.
- **Adopted by:** the maintainer approved this exception in the
  [issue #116 plan](https://github.com/axross/claude-loop-template/issues/116)
  (revision `dd15df6be61a`). It takes effect on the default branch when the
  maintainer merges the implementing change. The maintainer reaffirmed it for
  the changed CI reviewer by approving the
  [issue #128 plan](https://github.com/axross/loop-engineering-template/issues/128)
  (revision `8b61126a1e62`) on 2026-12-25, with effect from the merge.
- **Reassess when:** the installed reading rule, CI reviewer or required
  coverage changes.
- **Status:** Active. Reassessed on 2026-12-25, when the CI reviewer changed:
  it now has every line of each changed file at hand, and reading unrelated
  lines stays optional.

### Deviation — the CI reviewer runs with the Claude App token

- **Installed rule:** `code-review` › Posted and CI Reviews › Running a Reviewer
  Safely in CI, checked at a21105e. It asks for least-privilege credentials:
  read code, write review comments, never write contents.
- **Counterexample:** the reviewer's `gh` calls run under the Claude App token
  that claude-code-action mints and exports as `GITHUB_TOKEN` and `GH_TOKEN`.
  The job asks for read access to contents, but nobody has observed which scope
  the App grants. The App's installation grant includes contents write
  (claude-code-action `docs/security.md`, read at the `v1` revision 4411a9e).
  The job's own scopes do not bound those calls.
- **What this project does instead:**
  - the job holds only `contents: read`, `pull-requests: read` and
    `id-token: write`, and the checkout persists no credentials;
  - the job verifies the default target and prepares the diffs itself, so the
    reviewer has no Git commands;
  - tool rules restrict comment commands and deny edits, forked subagents and
    direct reads of Git metadata and process files. Subagents work under the
    same rules, and only their prompt keeps them from posting. Neither tool
    settings nor instructions guarantee isolation or restrict the App grant to
    this PR.
- **Remaining exposure:**
  - The usage token reaches only the last step, which starts after Claude has
    ended. A process or a changed program path left over from the review could
    still reach it. The only control that remains is that this token can only
    write logs.
  - More agents read untrusted pull request text, with the same tools and
    tokens.
  - The repository variable `CLAUDE_REVIEW_RUNNER` can move the job, with no
    reviewed change, to a runner without subprocess isolation. This repository
    does not set it.
- **Why:** a different token changes the posting identity; the App token posts
  as `claude[bot]`, as the template's own review summary on
  [PR #103](https://github.com/axross/claude-loop-template/pull/103#issuecomment-7487624920)
  shows. The library accepts the same exception for its own reviewer, for
  attribution and posting ([register entry at `1d021a2`](https://github.com/axross/skills/blob/1d021a20a58eed1762129cac9a7909d430c1d83b/docs/operations/agent-skills.md#deviation--claude-app-token-and-the-actions-token-trial)).
  The maintainer chose to keep the App token and to record the remaining
  difference from the installed rule.
- **Scope:** the token of `.github/workflows/claude-review.yaml` and what that
  job's other credentials are exposed to.
- **Adopted by:** the maintainer merged
  [PR #92](https://github.com/axross/claude-loop-template/pull/92); the grounds
  were revised by the change that
  [#104](https://github.com/axross/claude-loop-template/issues/104) tracks and
  by the change that
  [#107](https://github.com/axross/claude-loop-template/issues/107) tracks.
  The maintainer reaffirmed the risk with the revised safeguards in the
  [issue #116 plan](https://github.com/axross/claude-loop-template/issues/116)
  (revision `dd15df6be61a`), and reaffirmed the decision with the current
  grounds in the
  [issue #123 plan](https://github.com/axross/loop-engineering-template/issues/123)
  (revision `c308a4b8390e`). The maintainer reaffirmed it again, with the
  exposure above, by approving the
  [issue #128 plan](https://github.com/axross/loop-engineering-template/issues/128)
  (revision `8b61126a1e62`) on 2026-12-25, with effect from the merge.
- **Reassess when:**
  - the installed `code-review` section changes;
  - the action changes its token exchange;
  - the App's grant changes;
  - the workflow's token inputs, job permissions, runner, tool grants,
    subagents or usage step change.
- **Status:** Active.

### Deviation — Claude CI reads prepared diffs

- **Installed rule:** `code-review` › Posted and CI Reviews › Running a Reviewer
  Safely in CI, checked at a21105e. It runs the reviewer against the diff read
  through the platform API.
- **Counterexample:** a long `gh pr diff` output cannot be reliably cut into
  parts with the few commands that the reviewer may run, and it shows three
  lines of context. A change that contradicts a line far from it needs the whole
  file.
- **Local rule:** the job builds
  [two diff files](../operations/review-automation.md#what-the-reviewer-reads)
  with Git from the merge base and the head, and the reviewer reads them with
  its file tools. It uses `gh pr diff` only when a file cannot be read.
- **Why:** the reviewer gets every line of each changed file without a Git
  command or a head checkout. The rule's aim holds: the base is checked out,
  the head is not, and both files lie outside the workspace and every
  instruction path. GitHub can refuse an anchor on a very large change, which
  the reviewer then posts as a pull request comment.
- **Scope:** only the Claude CI workflow.
- **Adopted by:** the maintainer approved this exception by approving the
  [issue #128 plan](https://github.com/axross/loop-engineering-template/issues/128)
  (revision `8b61126a1e62`) on 2026-12-25. It takes effect on the default
  branch when the maintainer merges the implementing change.
- **Reassess when:** the installed rule or the preparation of the files changes,
  or a round shows a prepared diff that differs from the pull request's change.
- **Status:** Active.

### Deviation — Claude CI takes unlisted files from the checkout

- **Installed rule:** `code-review` › Review Scoping › Reading Surrounding
  Context, checked at a21105e. It requires reads at the reviewed revision, by
  retrieval or from a checkout of that revision, not from a local tree that
  shows another one.
- **Counterexample:** a check needs a file that the pull request does not
  change. No head checkout exists, and the reviewer has no Git commands.
- **Local rule:** the checkout copy counts as the reviewed content of a path
  that the diff with whole files does not list, or lists with a mode change
  alone. A path through a symbolic link is judged by the file it resolves to at
  the head.
- **Why:** a merge keeps the default branch's content of such a path. The
  checkout holds the tip of the default branch, so an unlisted file can differ
  from the head when the base has moved, and the copy then holds what the merged
  tree will hold.
- **Scope:** only the Claude CI workflow. It does not cover a file that the
  default branch renamed or deleted and the pull request changes: the reviewer
  reports a gap when a check depends on the copy under a new name.
- **Adopted by:** the maintainer approved this exception by approving the
  [issue #128 plan](https://github.com/axross/loop-engineering-template/issues/128)
  (revision `8b61126a1e62`) on 2026-12-25. It takes effect on the default
  branch when the maintainer merges the implementing change.
- **Reassess when:** the installed rule changes, that diff stops listing every
  changed path or holding every line of each changed text file, or a round
  relies on a copy that differs from the merged content.
- **Status:** Active.

### Deviation — Claude CI divides a review among subagents

- **Installed rule:** `code-review` › Escalation and Decisions › The Reviewer
  Reports, It Does Not Act, checked at a21105e. The review is not delegated
  elsewhere.
- **Counterexample:** the review plugin hands its steps, such as the search for
  bugs, to subagents.
- **Local rule:** the main session may use
  [subagents of the same round](../operations/review-automation.md#subagents-and-model).
  They return their results to it, and it alone is told to post.
- **Why:** the plugin keeps its own division of work, and the review does not
  leave the round.
- **Scope:** only the Claude CI workflow.
- **Adopted by:** the maintainer approved this exception by approving the
  [issue #128 plan](https://github.com/axross/loop-engineering-template/issues/128)
  (revision `8b61126a1e62`) on 2026-12-25. It takes effect on the default
  branch when the maintainer merges the implementing change.
- **Reassess when:** the installed rule, the plugin's steps or the subagents'
  tools change.
- **Status:** Active.

### Deviation — links between repository files stay relative

- **Installed rule:** `technical-writing` › Links and Addressability, and
  Cross-References › Portable targets, checked at 1d021a2. A link that leaves a
  documentation set is a fixed, durable URL.
- **Counterexample:** the [placement convention](../contributing/documentation.md#connect-the-page-to-its-readers)
  links to the routing table in `AGENTS.md`. As a fixed URL, that link would
  take the readers of every copy of this template to the template's own file
  instead of theirs.
- **What this project does instead:** a project document, inside `docs/` or
  outside it, links to another file of this repository with a relative path.
- **Why:** people copy this repository, and a relative link follows the copy.
  CI fails on a broken inline link to a Markdown file anywhere, and on any broken
  link or heading in `docs/`. In a document outside `docs/`, CI does not check a
  link's heading or a link to another kind of file. Both checks run in
  `template-checks.yaml`, which adaptation deletes. An adopted project keeps
  them only if it copies both jobs into its own workflow.
- **Scope:** links to files of the same repository that leave `docs/`, and those
  in a document outside it, such as `AGENTS.md` or `REVIEW.md`. Links between
  pages in `docs/` are relative under the installed rule itself. Links to other
  sites and repositories, and citations in an exported bundle, follow the
  installed rule. This entry does not cover links into an installed skill, which
  a document names instead.
- **Adopted by:** the maintainer approved this exception in the
  [issue #123 plan](https://github.com/axross/loop-engineering-template/issues/123)
  (revision `c308a4b8390e`). It takes effect on the default branch when the
  maintainer merges the implementing change.
- **Reassess when:**
  - the installed rule changes;
  - `docs/` is distributed apart from the repository;
  - a check stops resolving these links.
- **Status:** Active.

### Gap — `application-security` is silent on authentication lockout and session-cookie ownership

- **Uncovered concern:** `application-security` presents itself as an OWASP Top
  10:2025 lens, and that list's A07 is Authentication Failures, which the
  installed coverage section does not mention. Checked at 1d021a2, no topic of
  the skill covers authentication itself. Two rule
  classes any project with a login needs have no home in the installed set:
  - **Lockout thresholds.** A lockout duration below 5 minutes, a max-attempt
    count above 5, or the removal of the lockout configuration block entirely.
    Lockout is the only cost imposed on password guessing, so relaxing it turns
    a login form into a brute-force oracle, and it relaxes in a one-line diff
    that reads like a config tweak.
  - **Session-cookie ownership.** A component or request handler reading or
    writing session cookies directly instead of going through the project's
    authentication system, or implementing its own auth cookie or token beside
    the one that system already provides. Cookie names, flags, and rotation are
    that system's internal details, so a second reader desyncs silently whenever
    it changes them.
- **Adjacent coverage:** none of the installed skills states either rule.
  `declarative-component-ui`, which the template does not install, says that a
  cookie's presence is not proof of access. It sets no lockout threshold and no
  owner for the session cookie.
- **Scope:** a project with authentication. Until the gap closes, such a project
  states these thresholds in its own `docs/conventions/security.md` and reviews
  against them there.
- **Adopted by:** the maintainer merged [PR #79](https://github.com/axross/claude-loop-template/pull/79)
  and the revised entry in [PR #80](https://github.com/axross/claude-loop-template/pull/80).
- **Reassess when:** the installed `application-security` changes, or a refresh
  installs a skill that states either rule. A proposal upstream follows
  `agent-skill-management` and waits on the human's go-ahead; none is recorded
  here.
- **Status:** Active.
