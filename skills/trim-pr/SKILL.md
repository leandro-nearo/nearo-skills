---
name: trim-pr
description: Trim an existing PR or branch back to its original request. Use when a diff is overengineered, too large, or out of scope, and the user wants to cut it down while keeping the project's patterns.
---

# Trim PR

Reduce an existing diff to the change that was requested. Start from the base branch and justify what stays, because code that looks useful in a large diff often protects only other code in the same diff.

## 1. Find the request

- Read the PR title, body, comments, commits, and linked issue. Write the request in one sentence. Earlier commits often show it better than later fixes.
- Compare against the merge base, not the tip of the base branch: `git merge-base origin/<base> HEAD`.
- Read the nearest existing feature on the base branch. It is the model for structure, naming, error handling, and level of protection.

Ask the user only if two readings of the request would keep different behavior.

## 2. Classify every changed file

Put each file, or each hunk in a mixed file, in one group:

- **Core:** the request does not work without it.
- **Guard:** the new feature would break existing behavior without it. Name the concrete failure, such as a new job that blocks an old one.
- **Extra:** everything else, including refactors, new infrastructure, retries, locks, validation, and fixes for bugs that already existed.

Follow the chain behind each extra. If protection A exists only because of protection B, both go.

Finish when every file in the diff has a group.

## 3. Cut

- Create a local backup branch first. If there are uncommitted changes, ask the user how to preserve them before editing.
- Restore extra files from the merge base and delete the ones the PR added.
- Rewrite the core in the shape of the model feature when the current version depends on removed code. Keep guards to a few lines.
- Reuse what the base branch already has before keeping a new helper, type, or option.
- Check that the simpler version works where it runs, including build output, file paths, and default configuration. The model feature can have bugs of its own.
- Remove tests for deleted behavior. Keep tests for the request and for each guard.
- Treat migrations with care: one that has already run in a shared environment needs a new migration to undo it, not deletion.

## 4. Verify

- Search for references to everything removed.
- Run the focused tests, formatter, linter, and type check that the project instructions allow.
- Read the final diff from the merge base. Each hunk must be core or guard.

## 5. Hand over

Leave the result as unstaged changes. Commit, squash, push, or edit the PR only when the user asks. When asked to rewrite a pushed branch, fetch first, check for commits by other people, and use `--force-with-lease` with the expected commit.

Report in the user's language:

- The size before and after, in files and lines.
- What stayed and what was cut, grouped by behavior.
- Behavior lost with the cut, stated as what happens in practice. Say which limits already existed on the base branch.
- Real bugs among the extras that deserve their own PR.
- Checks that did not run, the backup branch name, and whether the PR title or body is now outdated.
