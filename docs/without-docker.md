# gmail-mcp without Docker

The [README](../README.md) runs gmail-mcp in Docker. It also runs as a plain command on your own machine: then agents on that machine start it themselves, over stdio, with no token and no network, and the sign-in lives in your keychain. You can use both; each keeps its own sign-in. You need the OAuth client either way ([step 1](../README.md#getting-started)).

## Install

You need Python 3.12 or newer and [uv](https://docs.astral.sh/uv/). Install gmail-mcp as a command on your `PATH`:

```bash
uv tool install git+https://github.com/cart1984/gmail-mcp
```

Or from a local checkout (edits take effect right away): `uv tool install --editable ~/projects/gmail-mcp`.

## Sign in

Once per machine:

```bash
GMAIL_MCP_CLIENT_ID=<client id> GMAIL_MCP_CLIENT_SECRET=<client secret> gmail-mcp login
```

Your browser opens Google's sign-in page. Choose the account, allow reading your mail (tick the box if Google shows one), and the command finishes by itself: Google sends the answer back to `http://localhost` on a free port. If no browser opens, open the URL it prints.

`gmail-mcp status` shows who is signed in, `gmail-mcp logout` deletes the sign-in here. All agents on the machine share this one sign-in.

**Where it's kept:** in your OS keychain. Where there's none (headless Linux), in a file, `~/.config/gmail-mcp/token-cache.json`, mode 0600. It holds the refresh token and your address, isn't encrypted, and with the client secret it's enough to read your mail: keep it where only you can. `GMAIL_MCP_TOKEN_CACHE` and `GMAIL_MCP_CACHE_FILE` choose ([settings](../README.md#appendix-settings)).

## Add it to your agents

Every client starts the same command, `gmail-mcp`, with the client ID and secret set.

Claude Code:

```bash
claude mcp add --scope user gmail -e GMAIL_MCP_CLIENT_ID=<id> -e GMAIL_MCP_CLIENT_SECRET=<secret> -- gmail-mcp
```

Claude Desktop, Cursor, Gemini CLI (`claude_desktop_config.json`, `~/.cursor/mcp.json`, `~/.gemini/settings.json`):

```json
{
  "mcpServers": {
    "gmail": {
      "command": "gmail-mcp",
      "env": { "GMAIL_MCP_CLIENT_ID": "<id>", "GMAIL_MCP_CLIENT_SECRET": "<secret>" }
    }
  }
}
```

GUI apps on macOS may not see your shell's `PATH`; if the server doesn't start, use the full path from `which gmail-mcp` (usually `~/.local/bin/gmail-mcp`).

VS Code (user or workspace `mcp.json`):

```json
{
  "servers": {
    "gmail": {
      "type": "stdio",
      "command": "gmail-mcp",
      "env": { "GMAIL_MCP_CLIENT_ID": "<id>", "GMAIL_MCP_CLIENT_SECRET": "<secret>" }
    }
  }
}
```

Codex (`~/.codex/config.toml`):

```toml
[mcp_servers.gmail]
command = "gmail-mcp"
env = { GMAIL_MCP_CLIENT_ID = "<id>", GMAIL_MCP_CLIENT_SECRET = "<secret>" }
```

The other [settings](../README.md#appendix-settings) go into `env` the same way, e.g. `GMAIL_MCP_DOWNLOADS` to keep the originals of attachments you read.

## HTTP without Docker

For agents on other machines, e.g. on a server without containers:

```bash
GMAIL_MCP_CLIENT_ID=<id> GMAIL_MCP_CLIENT_SECRET=<secret> GMAIL_MCP_TOKEN=$(openssl rand -hex 32) \
  gmail-mcp serve --transport http --host <address>
```

Agents connect as in [Connecting agents](../README.md#connecting-agents). A token is required except on a loopback address, where `--no-auth` is allowed ([the HTTP server](interfaces.md#the-http-server)). It's plain HTTP; `compose.https.yaml` is for Docker only, so for HTTPS put a proxy of your own in front ([docs/proxies.md](proxies.md#your-own-proxy)).
