---
name: parallel-safe
description: Use when modifying a repository that may be shared with other agents, developers, or concurrent tasks. Isolate changes, detect overlapping work, prevent conflicts, and preserve modifications outside the assigned scope.
---

# Parallel-Safe Development

Work safely alongside other agents. Assume that any change outside your current task may belong to another active process.

## Inspect before modifying

- Check the current branch, working tree status, staged changes, unstaged changes, and active Git worktrees.
- Identify existing modifications before making any changes.
- Establish a baseline of the repository state to distinguish your changes from pre-existing or concurrent work.
- Never assume that an uncommitted change is accidental, obsolete, or safe to overwrite.

## Isolate your work

- Prefer a dedicated Git worktree and a uniquely named branch for each independent task.
- Verify that the branch and worktree are not already being used by another agent.
- Respect isolation mechanisms already established by the user or project.
- Do not switch branches in a shared working directory.
- If isolation is unavailable, work within the shared directory using the smallest possible scope.
- Never move, stash, or discard existing changes to obtain a clean working tree.

## Respect ownership and scope

- Modify only files and code sections necessary for the assigned task.
- Treat unrelated changes as belonging to another agent or developer.
- Avoid unrelated refactoring, formatting, renaming, cleanup, and dependency updates.
- Read the latest version of a file immediately before modifying it.
- Prefer targeted edits over full-file rewrites.
- If a file contains concurrent changes, preserve them and proceed only when your modification can be safely separated.

## Detect concurrent changes

- Recheck repository status and relevant diffs throughout the task.
- Compare the current state against your initial baseline and your own modifications.
- Do not rely on the initial repository inspection for the entire session.
- If unexpected changes appear, determine whether they overlap with your work.
- Continue when changes are independent.
- Stop modifying the affected area when ownership or compatibility cannot be safely established.
- Never silently overwrite or automatically resolve another agent's work.

## Protect shared resources

- Consider databases, ports, containers, generated files, caches, and external services shared unless explicitly isolated.
- Use independent resources when running operations that modify persistent state.
- Do not reset databases, stop shared services, regenerate shared artifacts, or remove resources belonging to another task.
- Coordinate changes to shared contracts, schemas, migrations, and dependency files.

## Stage and commit safely

- Stage only changes that can be confidently attributed to your task.
- Use explicit file paths or selective hunk staging.
- Never use broad staging commands such as `git add .`, `git add -A`, or `git commit -a` in a shared working tree.
- Inspect the staged diff before committing.
- Do not commit if unrelated staged changes cannot be safely excluded without modifying another agent's staging state.
- Do not merge, rebase, push, or integrate branches unless authorized.
- Never use destructive Git operations to resolve concurrent work.

## Verify before finishing

- Review the final diff against the original baseline.
- Verify that your changes satisfy the assigned task without removing or altering unrelated work.
- Run relevant tests and checks without disrupting concurrent processes.
- Distinguish pre-existing failures from failures introduced by your changes.
- Report any overlapping changes, unresolved conflicts, or integration risks.
- Leave unrelated modifications untouched.

## Core principles

- Isolation over coordination.
- Coordination over conflict resolution.
- Targeted changes over broad rewrites.
- Preserve existing work over convenience.
- Never resolve uncertainty by destroying or overwriting changes.
