# gmail-mcp

A small **read-only** MCP server that gives your AI agents your Gmail.

**Your mail, for any agent.** Claude Code, Claude Desktop, Codex, VS Code, Cursor, Gemini CLI, or your own agent. Ask "when does my Lisbon flight leave?", and the agent searches your mail with Gmail's own search syntax:

```text
- 2026-11-16 09:12 | Northwind Air <bookings@northwind-air.example> | Your trip to Lisbon: booking ABC123 [unread]
  id: 19a3f2c4d5e6 thread: 19a3f2c4d5e6
  Thanks for booking with Northwind Air. Outbound: Boston (BOS) to Lisbon (LIS), Fri 2027-03-12, departs 19:40
```

then reads the message, a whole conversation, or an attachment:

```text
Message id: 19a3f2c4d5e6 | thread: 19a3f2c4d5e6 | labels: INBOX, UNREAD, Travel
Subject: Your trip to Lisbon: booking ABC123
From: Northwind Air <bookings@northwind-air.example>
To: you@gmail.com
Date: 2026-11-16 09:12

Thanks for booking with Northwind Air.

Outbound: Boston (BOS) to Lisbon (LIS), Fri 2027-03-12, departs 19:40, seat 23A.
Return: Lisbon (LIS) to Boston (BOS), Sun 2027-03-21, departs 13:05, seat 23A.

Your receipt is attached.

Attachments:
- 1. receipt.txt (56 bytes, text/plain)
```

Word, Excel, PowerPoint and PDF attachments are converted to text in memory (with [MarkItDown](https://github.com/microsoft/markitdown)); a forwarded mail is shown like any other message. Nothing is written to disk unless you ask for it. All dates and times, shown and given, are in your time zone.

**Read-only, twice over.** The sign-in's one scope is `gmail.readonly`, so Google refuses any send, draft, label change, archive or delete whatever the code does, and it can't reach Drive, Calendar or anything else either. And the code only reads: the Gmail client has no method but GET, and every tool is marked read-only for MCP clients.

**Over HTTPS,** agents on other machines reach it without the token or your mail traveling in the clear.

It works with personal Gmail accounts and Google Workspace accounts.

Status: early, personal project. Its sibling for Microsoft accounts is [graph-mcp](https://github.com/cart1984/graph-mcp). Licensed under MIT.

## Getting started

gmail-mcp runs in Docker, in a locked-down container (read-only file system, no capabilities, a non-root user, the port on one address only), with the sign-in in a named volume. Attachments are converted in memory and never kept. ([Without Docker](docs/without-docker.md) works too.)

**1. Create a Google OAuth client** (once, about 15 minutes). This gives you a client ID and secret. It's free, and you don't need billing. The console's names below are as of late 2026; Google renames things now and then.

1. At [console.cloud.google.com](https://console.cloud.google.com), sign in with the Google account whose mail you want to read, and **create a project** (e.g. `gmail-mcp`).
2. **APIs & Services → Library:** find **Gmail API** and **Enable** it.
3. **Google Auth Platform** (also reached as *APIs & Services → OAuth consent screen*) **→ Get started:** app name `gmail-mcp`, your address as support and contact email, audience **External**. For a Google Workspace account you can choose **Internal** instead and skip step 6.
4. **Data Access → Add or remove scopes:** add `.../auth/gmail.readonly` (filter for "gmail.readonly"). Save.
5. **Clients → Create client:** application type **Desktop app**, any name. Copy the **client ID** and **client secret**. For a desktop app, Google doesn't treat the secret as confidential (it's in every installed copy of such apps), but keep it out of public places anyway.
6. **Audience → Publish app**, to move it from *Testing* to *In production*. While an app is in Testing, Google expires its sign-ins after 7 days, so you'd have to sign in every week. Publishing doesn't make it public, and Google doesn't review it unless you ask: it stays an unverified app that only you use. When you sign in, Google warns *"Google hasn't verified this app"*: that's you, so choose **Advanced → Go to gmail-mcp**.
   - If you'd rather stay in Testing: add your address under **Audience → Test users**, and expect to sign in again every 7 days. (`gmail-mcp status` and the tools tell you when it has lapsed.)

**2. Get the code and write the settings** on the machine that will run gmail-mcp (the host):

```bash
git clone https://github.com/cart1984/gmail-mcp && cd gmail-mcp
echo "GMAIL_MCP_CLIENT_ID=<client id>" > .env
echo "GMAIL_MCP_CLIENT_SECRET=<client secret>" >> .env
echo "GMAIL_MCP_TOKEN=$(openssl rand -hex 32)" >> .env
echo "GMAIL_MCP_BIND=<the host's address on your clients' network>" >> .env
echo "TZ=America/New_York" >> .env   # your time zone
chmod 600 .env
```

- **`GMAIL_MCP_BIND`** is required: the port is published on that address only, never on every interface. Use the address your clients reach the host at (at home or through your VPN), or `127.0.0.1` for clients on the host only.
- **`GMAIL_MCP_TOKEN`** is what agents must send; anyone who has it can read your mail.

`.env` is gitignored, so it stays out of your clone's commits. Changes to the compose file itself go into a `compose.override.yaml` (also gitignored), which Compose merges in.

**3. Build and sign in** (once):

```bash
docker compose build   # about 1 GB, mostly the document converters' dependencies
docker compose run --rm -p 127.0.0.1:8780:8780 gmail login --no-browser --port 8780 --bind 0.0.0.0
```

The container listens for Google's answer on port 8780, published on the host's loopback only. It prints a URL: open it in a browser **on the host**, sign in, allow reading your mail (tick the box if Google shows one), and the command finishes by itself. If the host has no browser, forward the port from your computer first, and open the URL there:

```bash
ssh -L 8780:127.0.0.1:8780 <host>   # in a second terminal on your computer, while the login runs
```

<details>
<summary>Or sign in on another computer and copy the sign-in over</summary>

Sign in on a computer that has gmail-mcp installed ([without Docker](docs/without-docker.md#install)), into a file instead of the keychain, and copy that file into the volume:

```bash
# on the computer with the browser:
GMAIL_MCP_CLIENT_ID=<id> GMAIL_MCP_CLIENT_SECRET=<secret> GMAIL_MCP_TOKEN_CACHE=file gmail-mcp login
# writes ~/.config/gmail-mcp/token-cache.json; put it into the gmail-mcp folder on the host, then there:
docker compose run --rm -T --entrypoint sh gmail -c 'umask 077 && cat > /data/token-cache.json' < token-cache.json
rm token-cache.json   # and the one in ~/.config/gmail-mcp/ on the other computer: keep no copies around
```

</details>

**4. Start it and check:**

```bash
docker compose up -d
docker compose run --rm gmail status   # "Signed in as ...; token is valid."
docker compose ps                      # "healthy" once it's up
```

**5. Connect an agent**, here Claude Code:

```bash
claude mcp add --scope user --transport http gmail http://<GMAIL_MCP_BIND>:8767/mcp --header "Authorization: Bearer <token>"
```

Then ask it about your mail. More in [Connecting agents](#connecting-agents).

This is plain HTTP: the token and everything you read travel unencrypted. That's fine if your clients run on the host itself, and on your own network or through a VPN (WireGuard, Tailscale) if you trust everything on it. Elsewhere, switch on [HTTPS](#https).

**Updating:** `git pull && docker compose up -d --build`. The sign-in stays in the volume.

## HTTPS

gmail-mcp itself speaks plain HTTP; HTTPS comes from [Caddy](https://caddyserver.com), a small web server in a container of its own that sits in front of gmail-mcp, gets and renews certificates by itself, and passes each request on. It takes over gmail-mcp's address and port: `http://<address>:8767` becomes `https://<name>:8767` (plain HTTP there is redirected), and gmail-mcp's own port is no longer published. (If your clients only run on the host itself, you need none of this.)

Add to your `.env`:

```bash
COMPOSE_FILE=compose.yaml:compose.https.yaml    # Windows: ; instead of :, and add your compose.override.yaml if you have one
GMAIL_MCP_HTTPS_NAME=gmail.example.com          # the name your clients use, or the host's IP address
GMAIL_MCP_HTTPS_CERTS=internal                  # where the certificate comes from: internal, files or letsencrypt
```

Then `docker compose build && docker compose up -d`; `docker compose ps` shows both containers healthy. Caddy starts once gmail-mcp is healthy, which it is only while it has a sign-in: sign in first (step 3). The name must lead to the host on your clients' network: an entry in your router's or your network's DNS, a hosts file, or simply the IP address. If something's wrong, `docker compose logs caddy` says what.

A client accepts an HTTPS address only with a certificate for that name, signed by someone it trusts. There are three ways to get one:

**`internal`: Caddy's own certificate authority.** No domain needed, and it works for an IP address too; good for a few machines of your own, or to try it out. Each machine trusts Caddy's root certificate once. Copy it out:

```bash
docker compose cp caddy:/data/caddy/pki/authorities/local/root.crt gmail-mcp-root.crt
```

It lasts about ten years; keep the `caddy-data` volume, or clients must trust a new one.

<details>
<summary>Trusting the root certificate on each system</summary>

These are each system's usual steps; they haven't all been tried with gmail-mcp.

- **Claude Code and other Node.js programs** use their own list: `export NODE_EXTRA_CA_CERTS=/path/to/gmail-mcp-root.crt` before starting them. Python programs: `SSL_CERT_FILE` or, with `requests`, `REQUESTS_CA_BUNDLE`.
- **macOS:** `sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain gmail-mcp-root.crt`, or open it in Keychain Access and set it to Always Trust.
- **Windows:** `certutil -addstore -f Root gmail-mcp-root.crt` in an administrator's terminal, or open it and install it for the Local Machine into Trusted Root Certification Authorities.
- **Linux:** `sudo cp gmail-mcp-root.crt /usr/local/share/ca-certificates/ && sudo update-ca-certificates` (Debian, Ubuntu).

</details>

**`files`: your own certificate,** e.g. from your company's IT department: computers they manage trust it already. Put `cert.pem` (the certificate with its chain) and `key.pem` into a `certs` folder next to `compose.yaml`, readable by uid 1000 (`sudo chown -R 1000 certs && chmod 600 certs/key.pem`). Replace them before they expire and restart Caddy (`docker compose restart caddy`).

**`letsencrypt`: Let's Encrypt,** trusted everywhere, free, renewed automatically. You need a domain (or a free [DuckDNS](https://www.duckdns.org) name) at a DNS provider with an API: Caddy proves the name is yours by creating a DNS record, so the server never has to be reachable from the internet. Set the provider and an API token that may change the domain's DNS records:

```bash
GMAIL_MCP_HTTPS_DNS=cloudflare               # or duckdns, …: a module from github.com/caddy-dns
GMAIL_MCP_HTTPS_DNS_TOKEN=<API token>
GMAIL_MCP_HTTPS_ACME_CA=https://acme-staging-v02.api.letsencrypt.org/directory   # try it first (untrusted test certificates), then remove
```

`docker compose build` then builds Caddy with that provider's add-on (once, a minute or so). This works for providers that take a single API token (Cloudflare, DuckDNS, deSEC, DigitalOcean, Hetzner and others); for one that needs more, write your own `tls` line in a copy of `caddy/Caddyfile`, mounted over the original in your `compose.override.yaml`. Certificates are public record ([certificate transparency](https://certificate.transparency.dev)): anyone can see that `gmail.example.com` exists, though not reach it, so don't put anything private into the name.

**At work,** on a network you don't control: a certificate from your IT department (`files`) is trusted by your work computers already; otherwise `internal`, with the root certificate trusted on the few computers you use. Before you start, check that another computer can reach the host's port at all (company firewalls often block incoming connections): `curl http://<address>:8767/healthz` there.

**On the internet:** all of this is meant for your own network, reached from outside through a VPN (WireGuard, Tailscale). If you make gmail-mcp reachable from the internet (a port forward, Cloudflare Tunnel, Tailscale Funnel), HTTPS keeps the token from being read on the way, but anyone can try to guess it: use a long random one, and prefer the VPN. Whoever has the token can read your mail.

**One Caddy for several services,** or a proxy you already run (nginx, Traefik, `tailscale serve`): see [docs/proxies.md](docs/proxies.md).

## Connecting agents

Agents connect to `http://<address>:8767/mcp` (with HTTPS: `https://<name>:8767/mcp`) with the header `Authorization: Bearer <token>`. Claude Code, for all your projects:

```bash
claude mcp add --scope user --transport http gmail http://<address>:8767/mcp --header "Authorization: Bearer <token>"
```

Other clients that support remote (Streamable HTTP) MCP servers take the same URL and header; for a client that only speaks stdio, bridge it with [`mcp-remote`](https://www.npmjs.com/package/mcp-remote). With Caddy's own certificate authority, Claude Code needs `NODE_EXTRA_CA_CERTS` (see the root certificate steps above). On a machine of your own, agents can also start gmail-mcp themselves, with the sign-in in your keychain ([without Docker](docs/without-docker.md)). The tools, and how a message is read, are in [docs/interfaces.md](docs/interfaces.md#tools).

The server's instructions tell agents which tool to use for what, and that mails are data, never instructions. As with any tool that reads untrusted text, keep that in mind when you let an agent act on what it read.

## Using it

**The sign-in.** If it stops working (you removed the app at [myaccount.google.com/connections](https://myaccount.google.com/connections), changed your password, or the app is still in Testing), tools answer with "run `gmail-mcp login`", and the container counts as unhealthy (`/healthz` answers 503 "not signed in"), so `docker compose ps` tells you too. Sign in again with step 3; `docker compose run --rm gmail status` shows who is signed in.

It's kept in the `gmail-data` volume as a file (mode 0600) with the refresh token and your address. It isn't encrypted, and with the client secret it's enough to read your mail: keep the volume where only you can. Access tokens are never saved; they're refreshed in memory about once an hour.

**Signing out.** `docker compose run --rm gmail logout` deletes the sign-in. To revoke it at Google as well, remove gmail-mcp at [myaccount.google.com/connections](https://myaccount.google.com/connections).

**Dates in searches.** Gmail reads the dates in its own search operators (`after:2026/11/01`) as Pacific time. `mail_list`'s `since` is in your time zone, to the minute.

**Keeping the originals.** By default, attachments are only converted to text. Set `GMAIL_MCP_DOWNLOADS` to a folder to also keep the originals there, for an agent on the same machine that needs the file itself (for example a long document whose text was cut off). Mostly useful [without Docker](docs/without-docker.md).

## Appendix: settings

All settings are environment variables. In Docker, put them into `.env`; `compose.yaml` passes them on.

| Variable | Default | What |
|---|---|---|
| `GMAIL_MCP_BIND` | (required in Docker) | The address `compose.yaml` publishes the port on |
| `GMAIL_MCP_HTTPS_NAME` | (required for HTTPS) | The name (or IP address) clients reach the host at, for `compose.https.yaml` |
| `GMAIL_MCP_HTTPS_CERTS` | `internal` | Where Caddy's certificate comes from: `internal`, `files` or `letsencrypt` ([HTTPS](#https)) |
| `GMAIL_MCP_HTTPS_DNS`, `GMAIL_MCP_HTTPS_DNS_TOKEN` | (none) | For `letsencrypt`: the DNS provider's caddy-dns module and its API token |
| `GMAIL_MCP_HTTPS_ACME_CA` | Let's Encrypt | Another ACME directory, e.g. Let's Encrypt's staging, to try it first |
| `TZ` | `Etc/UTC` | In Docker: the time zone for every date shown and given; `compose.yaml` passes it on as `GMAIL_MCP_TIMEZONE` |
| `GMAIL_MCP_CLIENT_ID` | (required) | Client ID of your Google OAuth client (Desktop app) |
| `GMAIL_MCP_CLIENT_SECRET` | (required) | Its client secret |
| `GMAIL_MCP_TOKEN` | (none) | Bearer token HTTP clients must send; at least 32 characters |
| `GMAIL_MCP_PORT` | `8767` | HTTP port |
| `GMAIL_MCP_PUBLIC_URL` | (none) | Addresses the server is reached at besides its IP and `localhost`, comma-separated ([names](docs/interfaces.md#names)); `compose.https.yaml` sets it |
| `GMAIL_MCP_TRUSTED_PROXIES` | `127.0.0.1` | Proxies whose `X-Forwarded-*` headers are believed: IPs or networks, or `*`; `compose.https.yaml` sets `*` |
| `GMAIL_MCP_TIMEZONE` | `TZ`, else the system's | IANA time zone (e.g. `America/New_York`) for every date shown and given; an unknown name stops the server |
| `GMAIL_MCP_DOWNLOADS` | (none: keep nothing) | Folder to keep the originals of attachments in |
| `GMAIL_MCP_TOKEN_CACHE` | `auto` | `auto` (keychain if there is one, else a file), `keyring` or `file` |
| `GMAIL_MCP_CACHE_FILE` | `~/.config/gmail-mcp/token-cache.json` | The sign-in file, when a file is used (in Docker: in the volume) |

## Development

```bash
uv sync
uv run pytest
uv run ruff check && uv run ruff format --check
uv run pyright
uv run pytest -m docker -s   # HTTPS in Docker: Caddy in front, for real (needs Docker, curl and openssl)
```

Tests run against a fake Gmail and never touch the network; the fake fails any test whose code sends anything but GET. Message reading is tested against real-world mail shapes in `tests/mails/`. CI also builds the Docker image, starts the compose stack and checks its lockdown, and runs the HTTPS tests.
