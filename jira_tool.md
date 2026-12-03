# jira_tool

`jira_tool` reads and updates Jira Cloud issues through the REST API. Agent workflows use it as a
fallback when Atlassian MCP isn't available.

## Install

~~~bash
pip install kizano
~~~

Requires Python 3.12 or later.

## Configuration

| Variable | Value |
|---|---|
| `ATLASSIAN_BASE_URL` | Your site, for example `https://example.atlassian.net` |
| `ATLASSIAN_EMAIL` | The account's email address |
| `ATLASSIAN_API_KEY` | An API token for that account |
| `LOG_LEVEL` | Optional. The stderr log level; defaults to `WARNING` |

## Output and exit codes

Each command prints JSON to stdout. Errors go to stderr with the request method, URL, HTTP status,
and Jira's error messages. Credentials and request headers never appear in them.

| Exit code | Meaning |
|---|---|
| `0` | Success |
| `1` | Jira returned an error, or the command couldn't do what you asked |
| `2` | Bad arguments or missing environment variables |

## get

`jira_tool get KEY`

Prints the issue, its comments, attachments, links, and subtasks. Every unset string reads `N/A`,
and subtasks are in ascending key order. `Agent Model`, `Agent Effort`, and `Sprint` are found by
field name, so they work even when a project uses its own field ID. `sprint` is the active sprint.
`description` and comment bodies are Jira wiki markup.

~~~console
$ jira_tool get KIZANO-1
{
  "key": "KIZANO-1",
  "summary": "Parent task",
  "status": "In Progress",
  "issue_type": "Task",
  "parent": "N/A",
  "sprint": "2026-DEC",
  "agent_model": "Sonnet",
  "agent_effort": "high",
  "assignee": "Mark Harris",
  "reporter": "Mark Harris",
  "labels": ["infrastructure"],
  "description": "h2. Goal\nShip it.",
  "links": [
    {"relation": "blocks", "key": "KIZANO-9", "summary": "Runner image", "status": "To Do"}
  ],
  "comments": [
    {"author": "kizano-agent", "created": "2026-12-02T10:05:00.000-0600", "body": "Run started."}
  ],
  "attachments": [
    {"id": "10", "filename": "run.log", "size": 9, "mime_type": "text/plain",
     "created": "2026-12-02T10:00:00.000-0600"}
  ],
  "subtasks": [
    {"key": "KIZANO-2", "summary": "First", "status": "Done",
     "agent_model": "Haiku", "agent_effort": "N/A"},
    {"key": "KIZANO-3", "summary": "Second", "status": "To Do",
     "agent_model": "N/A", "agent_effort": "low"}
  ]
}
~~~

The real output is indented JSON with one value per line; the example is compacted.

## transition

`jira_tool transition KEY STATUS`

Moves the issue to the named status. Matching uses the target status, not the transition's name,
and ignores case.

~~~console
$ jira_tool transition KIZANO-1 "ready for review"
{"key": "KIZANO-1", "from": "In Progress", "to": "Ready for Review"}
~~~

- If the issue is already in that status, the command changes nothing, notes it on stderr, and
  exits `0`, so a retried failure report doesn't fail.
- If no transition leads to that status, the command exits `1` and stderr lists the statuses you
  can reach: `KIZANO-1 can't move from In Progress to Done; available statuses: Agent Ready,
  Ready for Review`.

## comment

`jira_tool comment KEY [FILE|-]`

Adds a comment written in Markdown, from a file or from stdin when you omit the file or pass `-`.
Headings, bold, italics, strikethrough, inline code, links, nested lists, code blocks, quotes,
tables, and horizontal rules convert to Jira wiki markup. Code blocks in a language Jira doesn't
highlight render as `{noformat}`.

~~~console
$ printf '## Run failed\n\nSee **the log**.\n' | jira_tool comment KIZANO-1
{"key": "KIZANO-1", "comment_id": "10001"}
$ jira_tool comment KIZANO-1 report.md
{"key": "KIZANO-1", "comment_id": "10002"}
~~~

An empty comment exits `1`.

## attach

`jira_tool attach KEY FILE [FILE ...]`

Uploads one or more files. The command checks that every file exists before it uploads any.

~~~console
$ jira_tool attach KIZANO-1 a.log b.log
{"key": "KIZANO-1", "attachments": [{"id": "1", "filename": "a.log", "size": 1},
 {"id": "2", "filename": "b.log", "size": 1}]}
~~~

## download

`jira_tool download KEY [--name NAME] [-o PATH] [--force]`

- Without `--name`, saves every attachment into `-o` (a directory, created if missing) or the
  current directory. When two attachments share a filename, the newest one wins.
- With `--name`, saves the newest attachment with that filename. `-o` is the file to write, or a
  directory if one already exists at that path.
- A filename's directory part is dropped, so an attachment can't write outside the target.
- Existing files aren't overwritten unless you pass `--force`. The command checks before it writes
  anything.

~~~console
$ jira_tool download KIZANO-1 -o out
{"key": "KIZANO-1", "files": ["out/run.log", "out/escape.txt"]}
$ jira_tool download KIZANO-1 --name run.log -o latest.log
{"key": "KIZANO-1", "files": ["latest.log"]}
~~~

An unknown `--name` exits `1` and lists the attachment names.

## Python

The same code is importable:

~~~python
from kizano.tickets import JiraClient, TicketSummary, credentials_from_env, get_ticket_summary

client: JiraClient = JiraClient(credentials_from_env())
ticket: TicketSummary = get_ticket_summary(client, 'KIZANO-1')
~~~

See also [[jira_format]].
