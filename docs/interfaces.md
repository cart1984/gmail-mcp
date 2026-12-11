# Interfaces: the commands, the HTTP server and gmail-mcp's MCP tools

For scripts, your own clients and the curious: gmail-mcp's commands, what its HTTP server offers and how it checks who's asking, and the tools it gives agents. To use gmail-mcp, the [README](../README.md) is enough.

## Commands

| Command | What it does |
|---|---|
| `gmail-mcp serve` | Run the MCP server (also what `gmail-mcp` alone does). `--transport stdio` (default) or `http`, `--host`, `--port`, `--no-auth` (loopback only), `--public-url`, `--trusted-proxies` |
| `gmail-mcp login` | Sign in to Google in a browser. `--no-browser` only prints the URL; `--port` and `--bind` set where it listens for Google's answer (in a container: a fixed port, `0.0.0.0`) |
| `gmail-mcp status` | Who is signed in, and where the sign-in is kept |
| `gmail-mcp logout` | Delete the saved sign-in (to revoke it at Google too: [myaccount.google.com/connections](https://myaccount.google.com/connections)) |

In Docker, run them with `docker compose run --rm gmail <command>`.

## The HTTP server

`gmail-mcp serve --transport http` (what runs in Docker) listens on one port, 8767 by default:

| Path | What | Needs |
|---|---|---|
| `/mcp` | The MCP server over Streamable HTTP | the token as `Authorization: Bearer <token>` |
| `/healthz` | `"status": "ok"` while there's a sign-in, else 503 `"not signed in"`, which makes the container unhealthy | nothing |

**The token.** There are no accounts, just the one token (`GMAIL_MCP_TOKEN`, at least 32 characters, e.g. `openssl rand -hex 32`); anyone with it can read your mail. A token is required unless the server listens on a loopback address only and you pass `--no-auth` ([without Docker](without-docker.md#http-without-docker)). Such a server is for the machine it runs on only: it refuses every request that a proxy forwarded (they carry `X-Forwarded-For` or a similar header), `/healthz` included, and doesn't start with `GMAIL_MCP_PUBLIC_URL`.

### Names

The server only answers requests addressed to a name it knows: its IP addresses, `localhost`, and the addresses in `GMAIL_MCP_PUBLIC_URL`. Any other name gets `421` with a hint. This stops a malicious web page from reaching the server through a name of its own ("DNS rebinding"), which matters most with `--no-auth`. If you reach the server by a name, such as `http://nas.local:8767` or through a proxy at `https://gmail.example.com`, add that address to `GMAIL_MCP_PUBLIC_URL` (several are separated by commas). `compose.https.yaml` does this for its HTTPS name. Requests from web pages (with an `Origin` header) must come from the server's own address, one of those names, or a loopback address (`localhost`, `127.0.0.1`).

**Plain HTTP.** The server itself speaks plain HTTP: the token and everything you read travel unencrypted. HTTPS comes from a proxy in front ([HTTPS](../README.md#https)).

## Tools

All read-only.

| Tool | What it does |
|---|---|
| `whoami` | Which account is signed in, with message and thread counts |
| `mail_labels` | Labels with unread and total counts: system labels first, then categories and your own |
| `mail_search` | Search all mail, Gmail syntax (`from:amazon`, `subject:"tax"`, `has:attachment`, `newer_than:30d`, `in:anywhere`) |
| `mail_list` | Newest messages with a label (by name or id), optionally unread only or since a date |
| `mail_get` | One message in full: headers, labels, text, numbered attachments |
| `mail_thread` | A whole conversation, oldest message first. Replies leave out the earlier mails they quote, since those are shown above them |
| `mail_attachment` | One attachment as text, by its number |

**How a message is read:** from its original bytes (Gmail's `raw` format), with Python's email package. The body is the plain-text version if there is one, else the HTML version as Markdown; text that sits between inline pictures is kept. Everything with a file name is an attachment, including inline pictures and calendar invites. A forwarded mail attached whole counts as one attachment.
