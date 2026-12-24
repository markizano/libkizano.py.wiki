# jira_tool

`jira_tool` reads and updates Jira Cloud issues through the REST API. Agent workflows use it as a
fallback when Atlassian MCP isn't available.

## Install

~~~bash
pip install kizano
~~~

Requires Python 3.12 or later.

## Configuration

`jira_tool` reads the `atlassian` section of `config.yml` through the library's `getConfig()`. Two
files can hold it, and values in the second override the first:

1. `/etc/kizano/config.yml`
2. `~/.config/kizano/config.yml`

~~~yaml
atlassian:
  email: <account email>
  base_url: https://<site>.atlassian.net/
  api_url: https://api.atlassian.com/ex/jira/<cloudId>
  api_key: <API token>
  admin_token: <admin API key>
~~~

| Key | Value |
|---|---|
| `api_url` | Where the REST API answers. See [API token](#api-token) for which address to use |
| `email` | The token owner's email address |
| `api_key` | An API token for that account |
| `admin_token` | An organization admin API key. Only [set-avatar](#set-avatar) reads it |
| `base_url` | The site address, for links. `jira_tool` doesn't read it |

The file holds credentials. Make the user that runs `jira_tool` its owner, and restrict it:

~~~bash
chmod 0600 ~/.config/kizano/config.yml
~~~

If a key is missing, `jira_tool` exits `2` and names the key and the files it checked. If a file
exists but can't be read or parsed, stderr says why without showing the file's content.

### Environment variables

| Variable | Value |
|---|---|
| `KIZANO_PROJECT` | Optional. The config directory's name; defaults to `kizano` |
| `LOG_LEVEL` | Optional. The stderr log level; defaults to `WARNING` |

Set `KIZANO_PROJECT` to give a service its own config. For example,
`KIZANO_PROJECT=kizano-agent-runner` reads `/etc/kizano-agent-runner/config.yml` and
`~/.config/kizano-agent-runner/config.yml`. Use a plain directory name, and don't set it to an empty
value.

### Upgrade from 1.2.0

Version 1.3.0 stopped reading the `ATLASSIAN_*` environment variables. Move each value to
`config.yml`:

| 1.2.0 variable | 1.3.0 key |
|---|---|
| `ATLASSIAN_API_URL` | `atlassian.api_url` |
| `ATLASSIAN_EMAIL` | `atlassian.email` |
| `ATLASSIAN_API_KEY` | `atlassian.api_key` |
| `ATLASSIAN_ADMIN_TOKEN` | `atlassian.admin_token` |

## API token

Create the token at <https://id.atlassian.com/manage-profile/security/api-tokens> with
**Create API token with scopes**, choose the Jira app, and give it the scopes below.

A scoped token only works through Atlassian's API gateway. Set `api_url` to
`https://api.atlassian.com/ex/jira/<cloudId>`; the same token sent to
`https://<site>.atlassian.net` fails with HTTP 401 or 404. To find the cloud ID, open
`https://<site>.atlassian.net/_edge/tenant_info`. An unscoped token (**Create API token**) still
uses `https://<site>.atlassian.net` as `api_url`.

Scopes limit what the token can call. The account still needs the Jira project permissions for
each command: Browse projects, Add comments, Create attachments, and Transition issues.

### Classic scopes

`read:jira-work` and `write:jira-work` cover every command.

### Granular scopes

Atlassian marks the granular scopes as beta. For a token that runs every command, grant all 25:

~~~text
read:attachment:jira
read:avatar:jira
read:comment.property:jira
read:comment:jira
read:field-configuration:jira
read:field.default-value:jira
read:field.option:jira
read:field:jira
read:group:jira
read:issue-details:jira
read:issue-meta:jira
read:issue-security-level:jira
read:issue.changelog:jira
read:issue.transition:jira
read:issue.vote:jira
read:issue:jira
read:project-category:jira
read:project-role:jira
read:project:jira
read:status:jira
read:user:jira
write:attachment:jira
write:comment:jira
write:issue.property:jira
write:issue:jira
~~~

Each command needs only some of them. "Issue read" below means `read:issue:jira`,
`read:issue-meta:jira`, `read:issue-security-level:jira`, `read:issue.vote:jira`,
`read:issue.changelog:jira`, `read:status:jira`, `read:user:jira`, `read:avatar:jira`, and
`read:field-configuration:jira`.

- `get`: every `read:` scope in the list except `read:attachment:jira` and
  `read:issue.transition:jira`.
- `transition`: issue read, plus `read:issue.transition:jira`, `write:issue:jira`, and
  `write:issue.property:jira`.
- `comment`: `read:comment:jira`, `read:comment.property:jira`, `read:group:jira`,
  `read:project:jira`, `read:project-role:jira`, `read:user:jira`, `read:avatar:jira`, and
  `write:comment:jira`.
- `attach`: `read:user:jira`, `read:avatar:jira`, `read:attachment:jira`, and
  `write:attachment:jira`.
- `download`: issue read, plus `read:attachment:jira`.

## Output and exit codes

Each command prints JSON to stdout. Errors go to stderr with the request method, URL, HTTP status,
and Jira's error messages. Credentials and request headers never appear in them.

| Exit code | Meaning |
|---|---|
| `0` | Success |
| `1` | Jira returned an error, or the command couldn't do what you asked |
| `2` | Bad arguments or missing configuration |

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

## set-avatar

`jira_tool set-avatar --user-id ACCOUNT_ID --image FILE`

Sets an account's avatar, such as a service account's, which Atlassian doesn't let you change in
the UI.

> **Unsupported endpoint.** Atlassian has no supported way to change a service account's avatar
> ([JRACLOUD-97763](https://jira.atlassian.com/browse/JRACLOUD-97763)). This command calls the
> internal Atlassian Administration endpoint from
> [AX-278](https://jira.atlassian.com/browse/AX-278), which Atlassian doesn't document and may
> change or remove without notice.

- `atlassian.admin_token` in `config.yml` must hold an organization admin API key, created in
  Atlassian Administration under Settings > API keys. The command needs none of the other keys.
- `--user-id` is the account ID shown when you open the account in Atlassian Administration, for
  example `712020:<uuid>`.
- `--image` is a PNG, JPEG or GIF file.

~~~console
$ jira_tool set-avatar --user-id 712020:3f1c9d1e-6a2b-4f0e-9c7d-1b2a3c4d5e6f --image agent.png
{"user_id": "712020:3f1c9d1e-6a2b-4f0e-9c7d-1b2a3c4d5e6f", "image": "agent.png"}
~~~

## Python

The same code is importable:

~~~python
from kizano.tickets import JiraClient, TicketSummary, credentials_from_config, get_ticket_summary

client: JiraClient = JiraClient(credentials_from_config())
ticket: TicketSummary = get_ticket_summary(client, 'KIZANO-1')
~~~

See also [[jira_format]].