---
type: Convention
title: Commit messages and titles
description: The form of a commit message, a pull request title and an issue title, what each type means for a release, and a command that checks a message.
---

# Commit messages and titles

Use this page before writing a commit message, a pull request title or an issue
title. The first two follow [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/),
so a reader or a release tool can tell what a change delivers from its first
line. These rules are this project's own and come before the defaults of an
installed skill.

Pull request and issue bodies are out of scope. For a pull request body, fill in
the [pull request template](../../.github/pull_request_template.md). Writing a
message needs no setup. The [check](#check-a-message) needs Node.js and a POSIX
shell.

## Write the header

The first line has this form:

```text
<type>[optional scope][!]: <description>
```

For example, `feat(lang): add Polish language` adds a feature in one area, and
`docs: correct project terminology` corrects documents across the project. Follow
these rules for the header:

- MUST keep the header on one line.
- MUST put a scope, if there is one, in parentheses directly after the type, and a `!`, if there is one, directly before the colon.
- MUST follow the colon with exactly one space and a short description in the imperative, with no period at the end.
- SHOULD keep the whole header under about 72 characters, so that `git log --oneline` shows it whole.
- SHOULD model a new message on the closest example on this page.
- SHOULD write the type and scope in lowercase. A reader MUST treat them as case-insensitive.

### Choose the type

Choose the type from what the diff delivers:

| Type | Use it for | Release effect when nothing breaks |
| --- | --- | --- |
| `feat` | A feature for users. MUST be used for one. | MINOR |
| `fix` | A bug fix for users. MUST be used for one. | PATCH |
| `build` | The build system or external dependencies | None |
| `chore` | Housekeeping that fits no other type, such as repository metadata | None |
| `ci` | CI/CD configuration, including pipeline and hosting settings | None |
| `docs` | Documentation only | None |
| `style` | Formatting or whitespace only | None |
| `refactor` | Code that neither fixes a bug nor adds a feature | None |
| `perf` | A performance improvement | None |
| `test` | Adding or correcting tests | None |
| `revert` | Reverting an earlier commit | None |

No other type is allowed. A release MUST follow the last column, and a type other
than `feat` or `fix` MUST NOT imply a release by itself.

### Choose the scope

A scope is optional. When present, it MUST be a noun that names the affected
part. Prefer a name from the project's layout, such as `api`, `auth` or a module.
A message SHOULD omit the scope when the change spans the project and no part is
primary.

## Mark a breaking change

A breaking change MUST carry at least one of two marks, whatever its type. Either
one is enough here, and both MAY appear together:

- **A `!` before the colon.** Without a footer, the description itself MUST say what breaks.
- **A footer.** Its token MUST be `BREAKING CHANGE` or `BREAKING-CHANGE`, in capitals, followed by a colon, a space and what breaks.

The commit MUST explain the effect on users and how they migrate, and the release
notes MUST carry both. This header does so by itself:

```text
feat(cli)!: replace --json with --format=json
```

This message uses the footer:

```text
refactor(config): read settings from a single file

Loading one file makes configuration order predictable.

BREAKING CHANGE: config.local.json is no longer read. Move its settings
to config.json.
```

A release MUST treat either mark as MAJOR, whatever the type, unless the project
has stated that a breaking change before 1.0 is MINOR. After `0.4.2`, the next
release is `1.0.0`, or `0.5.0` in a project that has stated so. A `0.x` version
alone does not imply that decision.

## Add a body and footers

A body and footers are both optional. Use a body for context or migration notes,
and for the reason when the diff does not make it clear. These rules apply to both:

- MUST leave exactly one blank line after the header, and one between the body and the footers.
- SHOULD wrap body lines at about 72 characters, except for URLs and code.
- MUST write each footer as a token, then `: ` or ` #`, then its value, such as `reviewed-by: Z` or `refs #123`.
- MUST use hyphens instead of spaces in a token. Only `BREAKING CHANGE` may contain a space.
- SHOULD write other tokens in lowercase. A reader MUST treat them as case-insensitive.
- MAY continue a value over several lines. It ends at the next footer or at the end of the message.

Without a body, the footers follow the header after a blank line. A revert names
the commits it undoes:

```text
revert: remove Polish translations

refs: 676104e, a215868
```

## Title a pull request or an issue

A squash merge can turn the pull request title into the commit subject on the
default branch, so the title follows the same rules as a header. Write titles
this way:

- MUST title every pull request with a header, whatever the merge method.
- SHOULD use the type of the primary change when a pull request spans several types, such as `ci` for a pipeline change with a small documentation edit.
- MUST keep body text and footers out of the title. They belong in the pull request description.
- MUST title an issue in plain prose that states the problem or the deliverable, without a type.

When a change breaks something and its title could become the whole commit message,
make the title itself mark the break and say how to migrate: `refactor(config)!: drop config.local.json, move settings to config.json`.

## Check a message

No hook or CI job checks a message, so whoever writes one MUST check it, and SHOULD
run this command before committing and before setting a pull request title. The
command needs only Node.js and a POSIX shell such as Bash or Zsh.

Save the message to a file and name that file in the last line, or leave the name
out to read the message from standard input:

```sh
node -e '
const types = "feat fix build chore ci docs style refactor perf test revert".split(" ");
const file = process.argv[1];
let raw = "";
try {
  raw = require("node:fs").readFileSync(file || 0, "utf8");
} catch (error) {
  console.error("cannot read the message: " + error.message);
  process.exit(2);
}
if (file === undefined && raw.trim() === "") {
  console.error("no message given");
  process.exit(2);
}
const lines = raw.replace(/^\uFEFF/, "").replace(/\r\n/g, "\n").split("\n")
  .filter((line) => line.startsWith("#") === false)
  .join("\n").replace(/\n+$/, "").split("\n");
const [header, ...rest] = lines;
const errors = [];
const warnings = [];
const match = header.match(/^([A-Za-z]+)(\(([^)]*)\))?(\x21)?: (.*)$/);
if (header.trim() === "") errors.push("the header is empty");
else if (match === null) errors.push("the header is not <type>[(scope)][\x21]: <description>");
else {
  const [, type, , scope, , description] = match;
  if (types.includes(type.toLowerCase()) === false) errors.push("unknown type: " + type);
  else if (/[A-Z]/.test(type)) warnings.push("write the type in lowercase");
  if (scope?.trim() === "") errors.push("the scope is empty");
  if (description.trim() === "") errors.push("the description is empty");
  else if (description.endsWith(".")) errors.push("the description ends with a period");
  if (header.length > 72) warnings.push("the header has " + header.length + " characters");
  if (rest.length > 0 && rest[0].trim().length > 0) errors.push("the second line is not blank");
  for (const line of rest) {
    const token = line.match(/^breaking[ -]change(?=:| #)/i);
    if (token && /[a-z]/.test(token[0])) errors.push("write in capitals: " + token[0]);
  }
}
for (const text of warnings) console.error("warning: " + text);
for (const text of errors) console.error("error: " + text);
if (errors.length > 0) process.exit(1);
console.log("The checked parts of the message are valid.");
' message.txt
```

To check a title or a header alone, pipe it in with
`printf '%s\n' '<header>' |` before `node`, and leave out `message.txt`.
If the header holds an apostrophe, save it to a file instead.

The exit status says what to do next:

| Exit status | Meaning | What to do |
| --- | --- | --- |
| 0 | The checked parts are valid. A warning about an uppercase type or a long header can still appear. | Check by eye what the command cannot, as listed below. |
| 1 | The message breaks a rule. Each one is printed. | MUST fix it and run the command again. |
| 2 | No message could be read. | Give a readable file or a message, and run the command again. If the error names `EAGAIN`, save the message to a file first. |

The command skips lines that start with `#`, as Git does in an edited message.
In its code, `\x21` stands for an exclamation mark.
The command cannot judge these points, so you MUST check them yourself:

- The type and scope fit the diff, and the description is accurate and imperative.
- Exactly one space follows the colon.
- Each footer has the right place, separator and value.
- A breaking change is marked, and its migration is explained.

After amending or rewriting commits, MUST check every rewritten message again,
including whether each breaking change still carries its mark.
