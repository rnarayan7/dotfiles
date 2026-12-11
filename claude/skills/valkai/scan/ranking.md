# Scan ranking

Score each open item by adding the points of every signal that applies. Sort by score, highest first; break ties by age, oldest first. Show the two signals that gave the most points next to each item.

## Signals

| Signal | Points | How to tell |
|---|---|---|
| I promised it | +5 | A message from me: "I'll", "will do", "on it", "can do", or the item is on a to-do list I posted. Not done yet. |
| Follow-up nudge | +4 each, max 2 | The asker wrote again after the first ask: "did you get a chance", "any update", "bump", a second @mention. |
| Named ask to me | +4 | A DM to me, or an @mention of me with a question or request. Not a cc or FYI. |
| Live incident | +4 | An alert still firing, or an outage or incident thread with activity in the last 24 hours. A customer name, "security" or "malware" in a title alone does not count. |
| Assigned to me by someone else | +2 | A Linear assignment from another person inside the window. |
| Urgent priority | +8 | Linear priority 1 on the item's ticket, or on the ticket joined to a Slack or GitHub item. |
| High priority | +4 | Linear priority 2, read the same way. |
| Low priority | −2 | Linear priority 4, read the same way. |
| Due soon | +2 | Due date within 3 days or past. |
| My PR is blocked | +2 | Changes requested or failing checks on my non-draft PR. |
| Age | +1 per 2 days, max 3 | Days since the first ask or assignment. |
| Direct review request | +1 | A PR that requests my review by name. Score a stack (several PRs from one author with the same ticket ID) as one item. |
| Lost track | +2 | I said "lost track", "forgot" or "sorry" about this item. |

## Icons

Use the icon of the signal that gave the most points: 🔥 live incident, 🤝 promised, 🔁 nudge, ⛔ named ask or blocked PR, 📅 due, priority or assigned, 👀 review request, 📌 other. Every item gets one emoji; never a bare bullet.

## Changing the rules

When I say an item should rank higher or lower, name the signal that misjudged it. Propose one change: a new signal, a new weight, or a sharper "how to tell". Edit this file only after I say yes. Keep a dated line under **History** for each change.

## History

- 2026-12-10: first version. Promises and nudges score above review requests; topic words no longer count as an incident.
- 2026-12-10: Linear priority sets rank: Urgent +8, High +4, Low −2 (was Urgent or High +2). To boost a Slack or GitHub item, `/scan add` it and set the ticket's priority.
