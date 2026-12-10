# /scan update [item]

Check whether scan items are done and bring their Linear tickets in line with what shipped. Show every proposed change and make them only after I say yes.

## 1. Resolve the items

The argument is any of these, and several may be given:

* **Number:** an item in the most recent scan in this conversation. If this conversation has no scan, run the scan first and use its numbering.
* **Linear:** an ID (`ENG-1234`) or issue URL.
* **GitHub:** a PR URL or `#1234` (repo `valkai-tech/onyx` unless the link names another).
* **Slack:** a message or thread link.
* **None:** every item in the most recent scan, as for a number.

For each item, find its ticket, PRs and Slack thread:

* Ticket from a PR: the `ENG-<n>` in its title or branch. From Slack: an `ENG-<n>` or Linear link in the thread, else `list_issues` with `query: "<the link>"`.
* PRs from a ticket: its attachments plus `gh pr list -R valkai-tech/onyx --state all --search "<ID> in:title" --json number,title,state,isDraft,mergedAt,url`.
* An item with no ticket: report its evidence and offer `/scan add`.

## 2. Load the tools

One ToolSearch call:

`select:mcp__linear__get_issue,mcp__linear__list_issues,mcp__linear__save_issue,mcp__linear__list_comments,mcp__plugin_slack_slack__slack_read_thread`

## 3. Collect the evidence

For each item, in parallel:

1. **Linear:** `get_issue` for status, description and attachments; `list_comments` for later notes.
2. **GitHub:** each PR's state, draft flag and `mergedAt`. For merged PRs, `gh pr view <n> -R <repo> --json files -q '.files[].path'`.
3. **Slack:** read the thread. Count a later message that says the work is done, fixed or no longer needed, from me or the asker.
4. **Terraform:** for each merged PR that changes files under `deployment/terraform/`, run step 4.

Run each Bash command on its own, with literal values and no shell variables.

## 4. Check Terraform applies

1. Map changed paths to stacks with `.github/terraform-stacks.json` (each stack's `dir`). A file under a stack's `dir` maps to that stack. A file under a shared module maps to every stack whose `.tf` files reference that module's `source`; grep for it.
2. List runs after the merge: `gh run list -R valkai-tech/onyx --workflow terraform.yml --branch main --created ">=<mergedAt date>" --json databaseId,displayTitle,conclusion,createdAt --limit 50`. The title lists the stacks the run selected.
3. For each stack, take the newest run after `mergedAt` that selected it and read its jobs: `gh run view <id> -R valkai-tech/onyx --json jobs -q '.jobs[] | "\(.name) \(.conclusion)"'`.
   * `Apply (<stack>)` succeeded, or `Plan (<stack>)` succeeded with no apply job (no changes): applied.
   * Apply failed, skipped or waiting for approval: not applied.
   * No run selected the stack: not applied.
4. A run with resource targets (`-target`) covers only those addresses. Treat it as applied only if its plan output shows the PR's resources.

## 5. Decide the change

Use the first rule that matches:

| Evidence | Change |
|---|---|
| Every PR merged, every Terraform stack applied, and the scope in the description shipped (check as in `/close-ticket` step 4) | Done |
| Slack or a comment says it is done or fixed with no PR (an ops change), and nothing contradicts it | Done, cite the message |
| Slack or a comment says it is no longer needed | Canceled, cite the message |
| Every PR merged, but a stack is not applied | No status change. List the stacks to apply. |
| Every PR merged, but part of the scope is missing | No status change. List what is missing. |
| An open, non-draft PR | In Review |
| An open draft PR, or work started with no PR | In Progress |
| Status In Review, but every PR closed without merging | In Progress |
| Another ticket's merged work covers it | Duplicate of that ticket |
| Nothing new | No change |

Never mark a ticket Done while a Terraform stack it changes is not applied.

## 6. Propose and apply

Show one line per item:

```
**Update: 3 items**
1. ENG-14937 · Backlog → Done · #15xxx merged Dec 10 · aws-prod applied Dec 10 (run 48594638209)
2. ENG-13801 · In Review → In Progress · #13586 closed, not merged
3. ENG-12736 · no change · #15xxx merged · not applied: aws-bayer, aws-align
```

Ask "Apply these?" and wait. On yes, `save_issue` each change (`state`, or `duplicateOf`), then `get_issue` each ticket again to confirm, since save responses can be stale. Report only changes that the re-read confirms.

Do not post in Slack, comment on PRs or remove worktrees. For a ticket that moved to Done, offer `/close-ticket` to remove its worktree.
