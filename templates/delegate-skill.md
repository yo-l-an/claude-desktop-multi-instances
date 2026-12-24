---
name: delegate-to-{{COMMAND}}
description: Delegate a task to {{COMMAND}}, a separate Claude Code instance with its own account. Use when the user names {{COMMAND}}, wants work run in parallel, wants a second opinion, or wants to spare this account's usage.{{DESCRIPTION}}
---
<!-- claude-profiles:generated -->

# Delegate to {{COMMAND}}

{{COMMAND}} is another Claude Code instance with its own account, usage limits, and history. It sees the files in the current directory and none of this conversation. If `echo "${CLAUDE_PROFILE_COMMAND:-claude}"` prints `{{COMMAND}}`, you are {{COMMAND}}: do the task yourself.

1. **Write the brief.** It is everything {{COMMAND}} knows: the goal and why, the paths involved, constraints and tests to run, and what to send back. Done when someone with no context could do the task from the brief alone.
2. **Run it** with the Bash tool, with a new random UUID per task and the flags the job needs (below):

   ```bash
   {{RUN}} -p --session-id <new-uuid> <<'BRIEF'
   <the brief>
   BRIEF
   ```

   It prints its final answer; a non-zero exit means it failed. For a task longer than a couple of minutes, use `run_in_background` and keep working.
3. **Verify** its answer: it is a claim, not proof. Done when every change it reports is confirmed in `git diff` or the files.

## Flags

In `-p` mode nobody answers permission prompts, so a tool that needs approval is refused.

| Job | Flags |
| --- | --- |
| Read, review, research | `--disallowedTools "Edit Write NotebookEdit"` |
| Edit files | `--permission-mode acceptEdits` |
| Run specific commands | `--allowedTools "Bash(npm test *)"` |
| Edit on a branch of its own | `--worktree <name>` |

Parallel delegated tasks each get their own files or their own `--worktree`.

## Check its usage

When the user asks how much {{COMMAND}} has left, or before handing it a large task, run `claude-profile-usage {{COMMAND}}`. It prints one line per limit, `session` (5 hours) and `weekly_all` (7 days), with the percent used and the reset time in UTC. It runs no model and costs no tokens. On `rate_limit_error`, try once more after a minute. On `not signed in` or `authentication_error`, report the usage as unknown: the sign-in renews the next time {{COMMAND}} runs.

## Follow up

Run `{{RUN}} -p --resume <same-uuid>` with the follow-up brief on stdin.

## Not found or not signed in

Ask the user to run `{{COMMAND}}` once in a terminal and sign in.
