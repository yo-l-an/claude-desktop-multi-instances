---
name: ask-{{COMMAND}}
description: Hand a self-contained task to {{COMMAND}}, a second Claude Code instance signed in with its own account, and get its answer back. Use when the user asks to delegate to {{COMMAND}} or to another Claude instance or account, wants work done in parallel, wants an independent second opinion or review, or wants to spare this account's usage limits.{{DESCRIPTION}}
---
<!-- claude-profiles:generated -->

# Delegate to {{COMMAND}}

`{{COMMAND}}` runs Claude Code with its own profile ({{CONFIG_DIR}}): its own sign-in, usage limits, settings, and history. It knows nothing of this conversation. You call it as a shell command; it works in the current directory and prints its final answer.

Do not use this skill when you are {{COMMAND}} yourself: if `echo "$CLAUDE_PROFILE_COMMAND"` prints `{{COMMAND}}`, do the work directly.

## Run it

Send the brief on stdin, so quotes and newlines survive. Make up a new random UUID for `--session-id` each time you delegate a new task; you need it to follow up:

```bash
{{COMMAND}} -p --session-id <new-uuid> <<'BRIEF'
<the brief>
BRIEF
```

It prints only its final answer. From PowerShell, pipe a here-string instead: `@'` on its own line, the brief, `'@` on its own line, then `| {{COMMAND}} -p --session-id <new-uuid>`.

In `-p` mode nobody answers permission prompts, so any tool that needs approval is refused. Choose flags for the job:

| Job | Add |
| --- | --- |
| Read, review, research, second opinion | `--disallowedTools "Edit Write NotebookEdit"` |
| Edit files | `--permission-mode acceptEdits` |
| Run specific commands | `--allowedTools "Bash(npm test *)"` |

Also useful: `--model sonnet` or `--model opus`, `--effort high`, `--add-dir <path>` for folders outside the current one, `--worktree <name>` to keep its edits on a branch of their own.

## Write the brief

{{COMMAND}} knows only what the brief says. Include:

- the goal, and why it matters;
- the files, folders, and commands involved, with paths;
- constraints: what not to touch, conventions, tests to run;
- what to send back (an answer, a summary of changes, a list of findings) and how long it should be.

## Read the result

Treat its answer as a report, not proof: check what it says it changed (`git diff`) before you tell the user the work is done. A non-zero exit code means it failed; its message says why.

To follow up in the same conversation, resume the session you named:

```bash
{{COMMAND}} -p --resume <same-uuid> <<'BRIEF'
<the follow-up>
BRIEF
```

Add `--output-format json` when you need the cost (`total_cost_usd`), turn count, or `is_error`; the answer is then in `result`. The JSON is long, so read only those fields.

## Long or parallel work

For a task that may take more than a couple of minutes, run the command in the background (Bash `run_in_background`) or give the call a long timeout, and keep working meanwhile. Several can run at once: give each its own files, or its own `--worktree`, so two never edit the same file.

If the command is not found, or says it is not signed in, ask the user to run `{{COMMAND}}` once in a terminal and sign in.
