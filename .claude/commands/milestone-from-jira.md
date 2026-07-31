---
description: Create a GitHub milestone from pasted Jira issue content (1 Jira issue = 1 milestone)
argument-hint: [pasted Jira issue content]
---

Delegate to the milestone-creator subagent to create a GitHub milestone from
this Jira issue content:

$ARGUMENTS

If nothing was pasted above, ask me to paste the Jira issue content
(key, summary, description, and due date if available) and then delegate.

Afterwards, report back the milestone number, title, due date, and URL — or,
if a milestone for that Jira key already existed, report the existing one and
the differences the agent found.
