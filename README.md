# Nexus connector

[Nexus](https://nexus-notes.de) is a personal organizer: tasks, notes, lists and projects live as nodes in one tree, and parts of the tree can be shared with other people. The Nexus connector lets AI assistants such as Claude and ChatGPT read and organize that tree for you.

This repository documents the connector. Nexus itself is a hosted service; its source code is not public.

```
https://nexus-notes.de/mcp
```

The connector is a remote [Model Context Protocol](https://modelcontextprotocol.io) server over Streamable HTTP. It needs a Nexus account with a confirmed email address.

## Connecting

| Client      | How                                                                                                    |
| ----------- | ------------------------------------------------------------------------------------------------------ |
| Claude      | On claude.ai or in the desktop app: Customize → Connectors → Add custom connector, then paste the URL. |
| ChatGPT     | On chatgpt.com: add a custom connector or app with the URL (developer mode while Nexus is not listed). |
| Claude Code | `claude mcp add --transport http nexus https://nexus-notes.de/mcp`, then `/mcp` to sign in.            |
| Others      | Any MCP client that supports remote servers with OAuth: add the URL.                                   |

The client then opens Nexus in the browser. Sign in, review what the app may do, and choose **Allow**. A connector set up on the web also works in the Claude and ChatGPT mobile apps.

## Authorization

Nexus is the OAuth 2.1 authorization server for its own endpoint:

- Authorization code flow with PKCE (S256) and rotating refresh tokens.
- Clients identify with a Client ID Metadata Document or register dynamically.
- One scope, `nexus`, covers reading and editing; `offline_access` adds a refresh token.
- Access tokens are bound to `https://nexus-notes.de/mcp` and expire after one hour.

You can disconnect an app at any time in **Settings › Connected apps**. That deletes its consent and every token it holds, and takes effect on its next request.

## Tools

| Tool           | Kind        | What it does                                                                                             |
| -------------- | ----------- | -------------------------------------------------------------------------------------------------------- |
| `orient`       | read        | Starting point: notes from earlier sessions, recently opened nodes, a map of the tree, what is due, tags |
| `browse`       | read        | An outline below a node, one to three levels deep                                                        |
| `read`         | read        | Up to 20 nodes in full: path, dates, link, description and children                                      |
| `find`         | read        | Search by words, tag, due date or status, anywhere or below a node                                       |
| `changes`      | read        | Recent activity in the tree, newest first, with who made each change                                     |
| `create_nodes` | write       | Create up to 50 nodes in one call, including a project with its tasks                                    |
| `update_nodes` | write       | Rename, describe, link, date, tag, complete, reopen or move up to 50 nodes                               |
| `delete_nodes` | destructive | Delete up to 20 nodes                                                                                    |
| `undo`         | write       | Revert this app's own changes of the last 7 days                                                         |
| `save_notes`   | write       | Keep short notes on how you organize Nexus, for later sessions                                           |

Every write applies at once, is attributed to the app that made it, and can be undone, by the app with `undo` or by you in **Settings › Connected apps**. An app never changes who can read a node: moves into or out of a shared Space are refused and left to you in the Nexus app.

## Things to ask

- "What's due this week?"
- "Add milk to my errands."
- "Turn these meeting notes into tasks under Launch."
- "Tidy up my Projects."

## Privacy and support

The connector reads only what your Nexus account can see, and only for apps you have allowed. What an assistant does with that content is governed by its provider's terms. See the [privacy policy](https://nexus-notes.de/privacy) ([German, authoritative](https://nexus-notes.de/datenschutz)).

Questions and problems: [kontakt@nexus-notes.de](mailto:kontakt@nexus-notes.de).
