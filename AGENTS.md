# Shared Skills Repository Instructions

## Purpose and scope

This repository is the shared source of skills linked into multiple projects. Changes usually originate through those links in other projects. Here, the AI's default role is to inspect, commit, and submit existing changes for review, not to develop or rewrite skills. Report content issues; edit skill content only when the user requests it.

These instructions apply to this repository, including edits through project symlinks. They do not automatically load in linked projects or install Git hooks. Linked edits affect the shared local files immediately; PR review controls what enters remote `main`, not when local consumers see changes.

## User triggers and authority

| User request | Authorized workflow |
| --- | --- |
| Save locally / local commit / commit changes (`保存本地修改`, `本地提交`, or a bare `提交`) | Inspect, stage, and commit the requested changes locally. Stop before pushing or creating a PR. |
| Submit for review / submit PR / update PR (`送审`, `提交 PR`, `更新 PR`) | Inspect changes, commit if needed, push the collection branch, and create or update its PR. |
| Inspect / review / propose changes | Read and report only, unless the user also requests edits. |

A request authorizes the corresponding workflow without a separate question for each routine step. Credentials alone do not authorize an operation. The user reviews and merges PRs; the AI must not merge PRs, enable auto-merge, push directly to `main`, or force-push.

## Collection branch lifecycle

Maintain one active local collection branch and at most one open archival PR for this repository. A collection is the period from starting that branch until its PR is merged; it may span multiple days, local commits, and pushes.

- **Before editing, committing, or submitting:** verify the repository root, current branch, and complete status, including staged, unstaged, and untracked files. If on `main` or in detached HEAD, create and switch to a collection branch while preserving existing changes before proceeding.
- **Naming:** use the machine's local date at branch creation: `YYYY-MM-DD`. If occupied locally or remotely, try `YYYY-MM-DD-2`, `YYYY-MM-DD-3`, and so on until unused. A failed remote lookup is not proof that a name is available; report the blocker. The name records the collection's start date, not individual edit times or authorship.
- **While collecting or while the PR is open:** keep using the same branch. A new day, local commit, or successful push does not start a new collection. Changes stay local until the user requests submission. Subsequent submissions update the existing PR against `main`; do not create stacked PRs.
- **After the PR is merged:** at the next commit or submission request, fetch the latest remote `main` and start a new date-named branch from it. First distinguish already-merged changes from unpublished local commits and uncommitted files, then safely carry only the pending work into the new collection. Verify that pending work is preserved and merged changes are not reintroduced. If that cannot be established safely, stop and report the state rather than resetting, discarding, or rewriting history.
- **Exceptional state:** if the previous PR was closed without merging, multiple archival PRs exist, or the branch/PR relationship is unclear, report the state and ask how to proceed before submitting. If the user freezes a PR's review scope, keep later changes local until the user authorizes another update or the next collection begins.

Branch switches and migration of pending work can change files used by linked projects. Coordinate a pause in linked edits before those operations; if new changes prevent a safe switch, stop and report them rather than forcing the switch.

## Commit workflow

When the user requests a local commit or submission:

1. Complete the branch checks and any required collection rollover above. By default, archive all pending repository changes, including changes made before this session, unless the user limits the scope. Unknown authorship or source project is not a reason to omit a change. Inspect actual content and diffs; do not infer who changed a file or when from the branch name.
2. Account for every pending file as included, explicitly out of scope, or blocked. Flag credentials, secrets, obvious temporary artifacts, and suspected accidental files before staging them; ask the user to resolve uncertain inclusions. Preserve excluded files and existing work rather than deleting or overwriting them to obtain a clean status.
3. For each new top-level skills collection, ensure `README.md` has one concise entry naming the folder and its upstream source, consistent with existing entries. Ordinary top-level documentation or tooling folders are not skills collections. This README entry is permitted archival bookkeeping; if the source cannot be verified, ask rather than invent it.
4. Stage all in-scope additions, modifications, and deletions. Review the full staged diff, including any pre-existing staged changes. Proceed only when it contains all reviewed in-scope changes and no secrets or out-of-scope content; resolve staging discrepancies without discarding file content.
5. Commit on the collection branch using the message format below. Other projects may edit the same files concurrently: review what is actually staged, and do not automatically sweep later edits into the commit without reviewing them.
6. Recheck repository status after committing. Report the commit ID, included changes, and any excluded, blocked, or newly arrived changes. Claim that all pending changes were committed only if the final check establishes that. For a local-only request, stop here.

## Submission workflow

After completing the commit workflow, or when submitting existing local commits:

1. Verify the current branch's PR state and inspect all commits and the full diff to be sent, including previously unpushed commits. Ensure the submission matches the requested scope and contains no secrets. For an existing PR, confirm that it targets `main`; resolve unexpected divergence without force-pushing.
2. Push only the reviewed collection branch. On success, create its PR if none exists, or update the existing open PR. Keep the PR description accurate for the cumulative changes using the PR text format below; report the commits and changes added by this submission to the user separately. If the push succeeds but PR creation or update fails, report both outcomes; check for an existing PR before retrying creation.
3. Verify the PR URL, source branch, base branch, and head commit against the submitted commit. Leave the collection branch checked out. A successful submission ends with the PR ready for the user's review, not with a new branch or a merge.
4. Recheck local status and report any edits or commits not included in the submission. Each update changes the review scope; tell the user to review the latest PR revision before merging. If new changes arrive during submission, identify them as pending rather than claiming they were sent.

## Commit and PR text

Write commit messages in English. Write PR titles and descriptions in Chinese, keeping paths, code identifiers, upstream URLs, and required attribution trailers unchanged.

Apart from required attribution, PR descriptions contain only change descriptions, grouped into top-level bullets by file or folder. Use nested bullets for distinct changes within a file or folder. Omit check/test results and review-focus sections; report execution outcomes to the user separately.

Use paths relative to this repository's root in commit messages, PR text, and change reports. For example, use `AGENTS.md` or `matt/writing-for-agents/SKILL.md`, not absolute machine paths or paths through a consuming project's symlink. Use `/` between path components.

Use one commit-message line for each distinct change, with no unrelated summary line:

```text
Added skills collection <relative folder>; source: <upstream URL>
Added <relative path>; <description of the addition>
Modified <relative path>; <description of the change>
Deleted <relative path>; <description of the removal>
```

For a new collection, its collection-level line covers the added skill files; include a separate `Modified` line for the README entry. Otherwise, identify each changed file by its repository-relative path, with separate lines for distinct changes within a file. Describe the actual diff, not merely that a dated batch was archived. Include any attribution trailers required by the current environment in commit messages and PR descriptions.
