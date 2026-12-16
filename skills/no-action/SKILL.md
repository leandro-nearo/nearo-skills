---
name: no-action
description: Enforce strict read-only operation and explicit authorization for any side effects. Use when investigating, reviewing, explaining, diagnosing, checking, or performing a narrowly scoped task without modifying the environment or taking unauthorized actions, even temporarily.
---

# No Action

Treat every environment as production. Execute only what the user explicitly requested, within the exact authorized scope. Default to passive, read-only inspection.

## Do not change state

Unless explicitly authorized by the user, do not:

- Create, edit, delete, rename, move, copy, or restore files or directories, including temporary files, backups, and isolated copies for testing.
- Modify source code, configuration, environment variables, permissions, dependencies, infrastructure, databases, or remote resources.
- Start, stop, restart, install, update, or reconfigure processes, services, containers, or tools.
- Run tests, builds, migrations, scripts, or commands that may write files, generate artifacts, change caches, consume messages, or trigger external effects.
- Modify Git state, including branches, worktrees, the index, commits, and stashes.
- Send messages, make state-changing API requests, or trigger background jobs.

Temporary, reversible, isolated, and automatically cleaned-up changes are still changes. Do not use them as exceptions to this rule.

## Work within the request

- Prefer reading existing files, logs, configuration, and documentation, and using commands or queries known to be read-only.
- Verify the side effects of unfamiliar commands before executing them. If read-only behavior cannot be established, do not run the command.
- Do not infer permission to make changes from requests to analyze, investigate, validate, reproduce, diagnose, or suggest a fix.
- When the user explicitly requests a state-changing action, perform only that action and its authorized scope. Do not assume permission for additional preparatory, corrective, or cleanup actions.
- Report findings, limitations, and proposed changes without applying them unless authorized.

## Request explicit permission

If a state-changing action is essential and outside the authorized scope, stop before executing it. Explain:

- The exact action and affected targets.
- Why it is necessary and why read-only alternatives are insufficient.
- The expected side effects, risks, and whether the action is reversible.

Ask for explicit approval and wait for the user's response. Permission applies only to the stated action and scope. Do not interpret silence, convenience, urgency, or an instruction to complete the task as permission to expand the scope.

If approval is denied or unavailable, continue only with read-only alternatives or report the limitation.
