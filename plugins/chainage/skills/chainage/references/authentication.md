# Connecting and signing in

## The server

- URL: `https://mcp.chainage.fluidzero.ai/mcp`
- Transport: remote MCP over HTTP. No local process, nothing to install on the
  server side.

## Installing

Run the installer in a terminal:

```
npx @fluidzero/chainage setup
```

It finds the AI clients on the machine, adds the Chainage server to each using the
client's own command where one exists, installs this skill where the client loads
skills, then signs in and calls `get_overview` to prove the connection works. For
clients configured only in their own settings page it gives guided steps with the
server URL to paste. The Chainage app's AI assistants page shows the same steps per client.

Without the installer: add a remote MCP server in the client with the URL above.

## Signing in

- The client signs the person in with OAuth the first time it calls the server: a
  browser page opens, the person signs in with their existing Chainage account and
  approves the client.
- Never ask the person for a password, a token, an API key or a code, and never
  accept one pasted into the chat. If they offer one, tell them it is not needed and
  that they should not share it.
- What the person can do comes from their Chainage account (organization and role),
  checked on every call. A token from another product does not work here.

## Access the organization must allow

An administrator chooses, on the AI assistants page of the Chainage app (Organization → AI assistants),
whether agents may connect for the organization:

| Setting | Effect |
|---|---|
| `off` | Every call is refused: 403 `AGENT_ACCESS_OFF` |
| `read` (default) | Read tools only; write tools are not listed (`AGENT_ACCESS_READ_ONLY` if called) |
| `write` | Read and write tools, each still limited by the person's role |

If the person asks to raise, record, decide, reassign or cancel and the write tools
are missing, tell them the organization is set to read-only and that an
administrator can change it there.

## Connected apps

Each person sees the apps they have connected on the AI assistants page, with when each
was last used, and can revoke any of them. A revoked app is refused at once
(`CONNECTION_REVOKED`), whatever it still holds. To use it again, the person
reconnects it from their client, which signs in again.

## Limits

- 120 calls a minute per person and 600 per organization. Above that: 429
  `RATE_LIMITED` with `retryAfterSeconds` (and a `Retry-After` header).
- Lists return at most 50 items per page (20 by default); `search_documents` at most
  25 passages; `read_document_pages` at most 20 pages a call.
- A dry run's `confirm_token` lasts 10 minutes.

Plan calls accordingly: one summary list beats many single reads.

## When sign-in fails

| Symptom | Cause | What the person does |
|---|---|---|
| 401 `UNAUTHENTICATED` on every call | Never signed in, or the sign-in expired | Reconnect Chainage in the client (it reopens the sign-in page) |
| 403 `FORBIDDEN` | Signed in with an account that has no active Chainage user | Sign in with their Chainage account, or ask their administrator for an invitation |
| 403 `AGENT_ACCESS_OFF` | Agent access is `off` for the organization | Ask an administrator to set it to read or write |
| `CONNECTION_REVOKED` | The app was revoked on the AI assistants page | Reconnect from the client |

Do not retry a 401 or 403 in a loop; the person has to act.
