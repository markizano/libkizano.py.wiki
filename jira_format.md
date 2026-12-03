# jira_format

`jira_format` renders the JSON from [[jira_tool]] `get` as text for a person to read. Every
section always shows; an empty one reads `N/A`.

## Usage

`jira_format [FILE|-]`

Reads the JSON from a file, or from stdin when you omit the file or pass `-`. Headings are bold
when stdout is a terminal, unless `NO_COLOR` is set.

~~~console
$ jira_tool get KIZANO-1 | jira_format
KIZANO-1: Parent task
Status: In Progress | Type: Task | Parent: N/A | Sprint: 2026-DEC
Agent model: Sonnet | Agent effort: high
Assignee: Mark Harris | Reporter: Mark Harris
Labels: infrastructure

Links:
  blocks KIZANO-9: Runner image (To Do)

Subtasks:
  KIZANO-2 [Done] First (Haiku, N/A)
  KIZANO-3 [To Do] Second (N/A, low)

Attachments:
  run.log (9 bytes, id 10)

Description:
h2. Goal
Ship it.

Comments:
kizano-agent (2026-12-02T10:05:00.000-0600):
Run started.
~~~

Input that isn't a `jira_tool get` result exits `1` with the reason on stderr.

## Python

~~~python
from kizano.tickets import format_ticket

text: str = format_ticket(ticket)               # plain text
bold: str = format_ticket(ticket, color=True)   # bold headings
~~~
