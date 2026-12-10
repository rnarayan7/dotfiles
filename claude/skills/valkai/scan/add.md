# /scan add <link>

Turn a link into a Linear ticket assigned to me, so `/scan` tracks it. Linear is the only store: the ticket holds the source link, and `/scan` reads the source again on each run to score it.

This is the one part of `/scan` that writes. Show the draft and create the ticket only after I say yes.

## 1. Load the tools

One ToolSearch call:

`select:mcp__linear__list_issues,mcp__linear__list_projects,mcp__linear__save_issue,mcp__plugin_slack_slack__slack_read_thread,mcp__plugin_slack_slack__slack_read_channel`

## 2. Read the link

Match the link and read what it points to:

* **Slack:** `…/archives/<channel>/p<ts>`, with an optional `thread_ts`. Turn `p1796778541808599` into `1796778541.808599`. Read the whole thread with `slack_read_thread` (use `thread_ts` when the link has it).
* **GitHub PR or issue:** `gh pr view` or `gh issue view` with `--json title,body,author,state,comments,url`.
* **Linear issue:** stop and say it is already a ticket. Offer to assign it to me instead.
* **Notion or Granola:** read it with that server's fetch tool if it is connected; else ask me for one line about the ask.
* **Any other link:** ask me for one line about the ask.

From what you read, find: who asks, what they want, any deadline, and whether I promised it.

## 3. Check for a duplicate

`list_issues` with `query: "<the link>"`, then with `query: "<2 or 3 key words of the ask>"`, `team: "Engineering"`, `limit: 10`. If an open ticket already holds the link or covers the same ask, stop and show it. Offer to assign it to me or add the link to it.

## 4. Pick the project

1. `list_projects` with `team: "Engineering"`, `state: "started"`, `limit: 50`, fields `name, summary, lead, url`.
2. `list_issues` with `query: "<key words>"`, `team: "Engineering"`, `limit: 20`, fields `title, project, statusType`. Count the projects of similar tickets.
3. Pick the project that matches both the project summary and the similar tickets. Give a one-line reason and one alternative. If nothing matches well, propose no project and say so.

## 5. Draft and confirm

Show the draft:

```
**Title:** <imperative, what to do: "Stop Terraform re-filing denied Bedrock quota requests">
**Project:** <name> (<reason>) · alt: <name>
**Priority:** <None unless the source shows urgency: an incident or a nudge → High>
**Due:** <only if the source names a date>
**Description:**
<2 or 3 sentences: who asked, what they want, why>

Source: <link>
```

Assignee is me, team Engineering, status Todo. Ask "Create it?" and wait.

## 6. Create

`save_issue` with `team: "Engineering"`, `assignee: "me"`, `state: "Todo"`, `title`, `description`, `project`, `priority`, `dueDate` if any, and `links: [{url: <link>, title: "Source: <Slack #channel | GitHub #N | …>"}]`. Keep the `Source: <link>` line in the description too: `/scan` and the duplicate check search for it.

Reply with the ticket ID and link only. Do not post in the source thread.
