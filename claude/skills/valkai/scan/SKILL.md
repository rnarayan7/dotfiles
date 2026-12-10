---
name: scan
description: Rank what people asked me across Slack, Linear and GitHub; add a link as a ticket; or update tickets that shipped. Use for /scan, /scan add, /scan update, "what's waiting on me".
argument-hint: "[days] | add <link> | update [number | ticket | PR | Slack link]"
---

# Scan for open loops

The scan is read-only; only `add` and `update` write, each after a yes. Do not post, react, comment, mark notifications read or change tickets. Offer follow-ups at the end (draft a reply, open a link, `/scan add` or `/scan update` an item); do them only after the user says yes.

Keep every reply short, in all modes: lead with the answer, use terse bullets, and leave out background and evidence the user did not ask for. Follow-up questions about an item get a few lines, not a report. Short lines do not mean fewer scan items: always list the top 10.

## 1. Read the arguments

* **add <link>:** follow `add.md` in this skill's folder and stop. Do not run the scan.
* **update [item]:** follow `update.md` in this skill's folder and stop.
* **Days:** a number sets the window. The default is 7. Compute `SINCE` (`YYYY-MM-DD`) with `date -v-<days>d +%F`.

## 2. Load the tools

One ToolSearch call:

`select:mcp__plugin_slack_slack__slack_search_public_and_private,mcp__plugin_slack_slack__slack_read_thread,mcp__linear__get_notifications,mcp__linear__list_issues,mcp__linear__list_comments`

If the Slack plugin tools are missing, load the same tools from `mcp__claude_ai_Slack__`. If a server is not connected, skip that source and name it in the footer.

## 3. Collect the data

Run every source in parallel. `MY_ID` is my Slack user ID from the Slack tool description.

1. **Slack, mentions of me:** `slack_search_public_and_private` with `keywords: ["<@MY_ID>"]`, `filters: "after:SINCE"`, `sort: timestamp`, `limit: 20`, `include_context: false`. Follow `cursor` until done. Use the default `detailed` format for every Slack search: `concise` leaves out channel IDs and `thread_ts`, which `slack_read_thread` needs.
2. **Slack, DMs and group DMs:** the same call with `filters: "after:SINCE"` and `channel_types: "im,mpim"`. Slack has no `to:` filter. Group results by conversation; keep a conversation only if its newest message is not mine. Drop bots and small talk.
3. **Slack, threads I am in:** the same call with `filters: "from:<@MY_ID> after:SINCE is:thread"`. Their threads are candidates for replies after mine.
3b. **Slack, my promises:** from the step 3 results and my DMs, keep messages where I commit to work: "I'll", "will do", "on it", "can do", "lost track", or a numbered to-do list. Read the thread; the promise is open if no later message, merged PR or closed ticket shows it done.
4. **Linear inbox:** `get_notifications` with `unreadOnly: true`, `limit: 50`. Keep only `createdAt` on or after `SINCE` and types for assignments, mentions and comments (`issueAssignedToYou`, `issueMention`, `issueCommentMention`, `issueNewComment`). Drop `issueUnblocked`, `issueStatusChanged` and project notices; the inbox holds months of them.
5. **Linear, my open tickets:** `list_issues` with `assignee: "me"`, `updatedAt: "-P30D"`, `limit: 250`, fields `title, status, statusType, priority, dueDate, updatedAt, url`. The result is large (about 70 KB) and is saved to a file; filter it with `jq` for `statusType` not `completed` or `canceled`, and list only Urgent or High priority, a due date, or tickets assigned in the window. Do not read the whole file.
5b. **Linear, tickets I added with `/scan add`:** `list_issues` with `assignee: "me"`, `query: "Source:"`, `limit: 50`, fields `title, status, statusType, priority, dueDate, createdAt, url, description`. Keep open tickets whose description has a `Source: <link>` line. Always list these, whatever their priority. Read each Slack source thread again (it counts toward the 30-thread cap) and score the ticket with the source's signals: the original ask, nudges after it, and promises. Join the ticket with the same Slack item from steps 1–3, so it shows once.
6. **GitHub, direct review requests:** `gh search prs "user-review-requested:@me" --state open --draft=false --json number,title,url,author,createdAt --limit 50` (there is no `--user-review-requested` flag). Use this, not `review_requested` notifications: those also list closed PRs and team requests.
6b. **GitHub mentions:** `gh api 'notifications?all=false&since=SINCET00:00:00Z' --paginate --jq '.[] | select(.reason == "mention" or .reason == "assign") | {reason, title: .subject.title, url: .subject.url, updated_at}'`. Turn API URLs into web URLs (`api.github.com/repos/O/R/pulls/N` → `github.com/O/R/pull/N`).
7. **GitHub, my PRs that need me:** two searches, no per-PR calls:
   * `gh search prs --author @me --state open --draft=false --review changes_requested --json number,title,url,repository`
   * `gh search prs --author @me --state open --draft=false --checks failure --json number,title,url,repository`
   Search cannot find merge conflicts; leave them out.

Run each Bash command on its own, with literal values and no shell variables.

## 4. Decide what is still open

A Slack item is **open** if all are true:

* It asks me something: a question, a request, a review, a decision, or "can you…". FYIs, thanks and announcements are not asks.
* The last message in its thread is not mine. Read the thread with `slack_read_thread` only when the search result does not show this. Read at most 30 threads; pick the newest direct asks first.
* I have not reacted to the ask with ✅, 👀 or a reaction that closes it.
* No one else answered it fully in the thread.

A Linear or GitHub item is open if it appears in its list in step 3. Drop a Linear notification when the issue has a later comment from me (`list_comments`, only for mentions and comments).

Join items about the same thing by ticket ID, PR number or link. One work item gets one line, with all its sources.

## 5. Rank

Read `ranking.md` in this skill's folder and score every open item with it. When I say an item is ranked wrong, follow its "Changing the rules" section.

## 6. Write the scan

Fit one screen. No tables. Link every item.

```
**Scan: last 7 days** · Slack 12 · Linear 4 · GitHub 5 open

**Top priorities**
1. 🤝 <one-line ask> · <person> · <age> · [link] · 14 (promised +5, nudged +4)
2. ⛔ <one-line ask> · <person> · <age> · [link] · 9 (named ask +4, assigned +2)
…10 items, fewer only when fewer are open. Icons and points come from ranking.md.

**Also open:** <n> lower items (say "all" to list them)
**Skipped:** <sources not connected, or "Slack threads capped at 30">
```

Write each ask as what the person wants, not the message text: "Davis wants a review of #15210 (Helm values)", not "hey can u look".

Put sensitive content (customer data, secrets, HR topics) at title level only.
