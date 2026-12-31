<a id="work-with-claude-code"></a>

# Work with development agents

Use these guides to configure a Claude Code checkout or choose a subagent
for a Claude Code or Codex session.

## Start a session

Choose the setup you need:

- [Activate and verify the checkout settings for your session](./session-settings.md).
- [Bootstrap a cloud session](./session-startup.md#bootstrap-a-cloud-session).
- [Enable edit and stop hooks in a supported session](./session-startup.md#enable-the-quality-hooks).
- [Verify telemetry after startup](./session-startup.md#verify-telemetry-after-startup).

## Adapt or diagnose a hook

Choose the hook by the event you observed:

- [Select the files to format or autofix after an edit](./edit-hook.md#select-files-for-formatting-and-autofix).
- [Diagnose a blocking lint or unit-test failure at stop](./stop-hook.md#blocking-failure).
- [Respond to a delivery reminder on a fully pushed branch](./stop-hook.md#delivery-reminder).

## Maintain skills and delegate work

Choose the change you are making:

- [Install, refresh or restore skills, including recovery from a rename](./install-skills.md).
- [Find the responsibility and fallback for each Claude Code role](./subagents.md#role-boundaries).
- [Assign an independent Claude Code reviewer](./subagents.md#assigning-the-reviewer).
- [Verify the reviewer pair](./subagents.md#verify-the-reviewer-pair) and
  check the [proposed direct review rules](./subagents.md#direct-review-assignments).
- [Use optional Codex subagents](./subagents.md#codex-subagents).
