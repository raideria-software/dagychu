# Dagychu Agent — MCP

Connect Cursor / Claude Desktop / other MCP clients to the **same tool registry** used by in-app Dagychu Agent.

## Streamable HTTP (recommended)

External clients connect with **URL + Bearer token only** — no Dagychu checkout, no local Python adapter.

| Endpoint | Role |
|----------|------|
| Core `POST/DELETE /agent/mcp` | Native Streamable HTTP (official MCP Python SDK, stateless JSON) |
| UI proxy `POST/DELETE /ui/agent/mcp` | Same protocol via the public UI host |
| `GET /agent/mcp` / `GET /ui/agent/mcp` | `405` + `Allow: POST, DELETE` (no standalone SSE back-channel) |
| Info `GET /ui/agent/mcp/info` | Tool list + copy-paste Cursor config |

Auth: `Authorization: Bearer <user API token>` with RBAC block **`ai_agent`**. Mutating tools also require the same block levels as the UI (`tasks` write, `scheduler` write, …).

**Works out of the box** on a normal Compose install: Cursor uses the public UI URL; `ui_backend` proxies to Core (`Host: api:…`). DNS-rebinding protection stays enabled and already allows the product Core service name `api` plus localhost — **no `.env` Host allowlist is required** for MCP.

Do **not** set `DAGYCHU_MCP_DISABLE_DNS_REBINDING=1`.

Community builds expose Community tools only; Enterprise adds edition-gated tools without changing the URL shape.

### Cursor `mcp.json`

```json
{
  "mcpServers": {
    "dagychu": {
      "url": "https://<your-dagychu-host>/ui/agent/mcp",
      "headers": {
        "Authorization": "Bearer <your-api-token>"
      }
    }
  }
}
```

Admin → Dagychu Agent → MCP copies the same block. Replace the host and token.

Token needs **`ai_agent` write/full** when auth is enabled (route policy treats POST as write). Prefer a dedicated API token with least privilege beyond Agent.

**SSO note:** when Dagychu UI uses OIDC SSO, operators sign in with the IdP button. That does **not** disable API-token Bearer for MCP: create a user API token in Admin and put it in `mcp.json` `headers.Authorization` (or use MCP OAuth below). The login screen may hide token paste (`AUTH_UI_ALLOW_TOKEN_LOGIN`); agents never used that screen.

## MCP OAuth (Enterprise, optional, off by default)

Since 3.6.0, Enterprise can let MCP clients sign in with OAuth instead of a pasted token. **Community has no MCP OAuth.** It is **off by default** (`MCP_OAUTH_ENABLED=false`); with it off, behavior is identical to 3.5.0. **Bearer API tokens keep working in both editions, always, including when OAuth is on** (and including when UI SSO hides token paste). Use OAuth when you want per-user sign-in, short-lived tokens and revocation; keep Bearer for scripts and CI.

Implemented against the MCP Authorization spec revision **2025-03-26** (Streamable HTTP). The server publishes Protected Resource Metadata and (Mode A) Authorization Server Metadata under `/.well-known/`; clients discover everything from the MCP URL.

### Modes

| Mode | `MCP_OAUTH_MODE` | Who issues tokens | Use when |
|------|------------------|-------------------|----------|
| **A — Built-in AS** (primary) | `builtin` (default) | Dagychu hosts authorize / token / client registration. Interactive login federates to your existing **OIDC** provider (Entra, Keycloak, Okta, Auth0, Google, generic) | You want Dagychu to be the OAuth server for MCP clients |
| **B — External AS / resource server** | `external_jwt` | Your IdP issues access tokens; Dagychu only validates the JWT (issuer + JWKS, audience/resource, expiry, scopes) and maps it to a Dagychu user. Client registration may be disabled | Your IdP already issues MCP-capable tokens |

Key settings (env):

| Variable | Default | Notes |
|----------|---------|-------|
| `MCP_OAUTH_ENABLED` | `false` | Master switch (Enterprise only) |
| `MCP_OAUTH_MODE` | `builtin` | `builtin` or `external_jwt` |
| `MCP_OAUTH_ISSUER` | request base URL | Mode A: public https base URL of Dagychu (set it explicitly behind a proxy). Mode B: the IdP issuer (falls back to `OIDC_ISSUER`) |
| `MCP_OAUTH_RESOURCE` | `<issuer>/ui/agent/mcp` | Resource identifier of the MCP endpoint |
| `MCP_OAUTH_JWKS_URI` | `<issuer>/.well-known/jwks.json` | Mode B signing keys |
| `MCP_OAUTH_AUDIENCE` | `MCP_OAUTH_RESOURCE` | Mode B required audience |
| `MCP_OAUTH_JWT_ALGS` | `RS256,ES256` | Mode B allowed algorithms (asymmetric only) |
| `MCP_OAUTH_REQUIRED_SCOPES`, `MCP_OAUTH_SCOPE_CLAIM`, `MCP_OAUTH_SCOPE_MAP_JSON`, `MCP_OAUTH_SUB_USERNAME_MAP_JSON` | — | Mode B scope and subject → Dagychu user mapping |
| `MCP_OAUTH_DCR_ENABLED`, `MCP_OAUTH_STATIC_CLIENTS_JSON` | `true`, — | Mode A client registration (dynamic or static) |
| `MCP_OAUTH_CODE_TTL_SEC` / `_ACCESS_TTL_SEC` / `_REFRESH_TTL_SEC` | 300 / 3600 / 30 days | Code, access and refresh lifetimes |
| `MCP_OAUTH_TOKEN_RETENTION_DAYS` | 90 | Cleanup of expired codes, tokens and completed sessions |
| `MCP_OAUTH_HISTORY_RETENTION_DAYS` | 90 | Authorization history retention (API Security) |
| `MCP_OAUTH_HISTORY_MAX_PER_MIN` | 120 | Insert cap for history events (abuse protection) |

Scopes: `mcp:read` (default), `mcp:write`, `mcp:admin`; higher scopes imply lower ones.

### Security model

- **Authorization Code + PKCE (S256)**; codes are single-use and short-lived. Plain PKCE is rejected.
- **Audience / resource binding:** tokens are valid only for the MCP resource; they are not accepted as general REST credentials.
- **Refresh tokens rotate**, with reuse detection.
- **Scopes** are checked per MCP tool and intersected with the user's RBAC — a scope never grants more than the user's role allows. Requested scopes are shown on consent; supported scopes are listed in the metadata (`scopes_supported`).
- Strict redirect URI matching; no token passthrough; blocked users lose access immediately.
- Mode A clients: dynamic client registration or static clients, managed under the Enterprise OAuth client admin (list / disable / delete).
- **API Security** records one authorization-history event per authorize / token issue / refresh / revoke / failed login — **not** per tool call. Operators can revoke one or all authorizations; users can revoke their own.

### Multi-worker / replicas

Federated MCP OAuth (and UI OIDC) store pending PKCE + authorize fields in Postgres (`oidc_pending_states`), not in process memory. Core may run uvicorn `--workers 2` or multiple api replicas. This is unrelated to Compose `WORKER_REPLICAS` (job-queue consumers).

### Connector icon (best-effort)

The server advertises `logo_uri` on OAuth AS metadata, serves `/favicon.png`, and includes `serverInfo.icons` on MCP `initialize`. Some clients (notably ChatGPT custom connectors) may still show a generic icon; reconnect the connector after deploy if branding updates.

### Cursor

Verified client: **Cursor** (and MCP Inspector). With OAuth enabled, configure the URL only and omit the `Authorization` header; Cursor opens the browser sign-in:

```json
{
  "mcpServers": {
    "dagychu": { "url": "https://<your-dagychu-host>/ui/agent/mcp" }
  }
}
```

Bearer config shown above still works unchanged. Other clients (Claude, ChatGPT, VS Code, generic) may work if they implement the same spec revision; behavior varies by client version, so test before rollout.

### Enablement checklist (Enterprise)

1. Edition is Enterprise (**Settings → License**) and `AUTH_ENABLED=true`.
2. Pick the mode; for Mode A set `MCP_OAUTH_ISSUER` / `MCP_OAUTH_RESOURCE` to the **public https URL** and confirm OIDC login works; for Mode B confirm the IdP issues tokens with the right audience.
3. Set `MCP_OAUTH_ENABLED=true`, recreate containers.
4. Connect Cursor via URL only, sign in, run a read tool, then a confirm-gated tool.
5. Confirm the event appears in **API Security → authorization history** and that revoke cuts access.
6. Confirm a Bearer token still connects.

## Legacy JSON-RPC bridge

Still available for custom automation:

- Core: `POST /agent/mcp/rpc`
- UI: `POST /ui/agent/mcp/rpc`

Same auth and `confirmed` / `delete_confirmed` rules.

## Optional stdio helper (operators with a checkout)

```bash
export DAGYCHU_MCP_URL="https://<your-host>/ui/agent/mcp/rpc"
export DAGYCHU_MCP_TOKEN="<token>"
python -m app.agent.mcp_server
```

Prefer Streamable HTTP for Cursor; stdio requires the Dagychu package on `PYTHONPATH`.

## Tools

### Read / FAQ (deterministic, prefer these)

| Tool | Purpose |
|------|---------|
| `list_capabilities` | What the agent can do |
| `list_pipelines` | Pipeline group/name catalog |
| `pipeline_input_preview` | Suggested `initial_input_json` / job input hints **before** create |
| `task_status` | Last run / success rate |
| `failed_jobs` | Failures + **log excerpts only** |
| `extract_job_log` | Deterministic ERROR/Traceback windows |
| `pipeline_fail_timeline` | When a pipeline last failed |
| `scheduler_next` | Next fire / enabled |
| `mute_status` | Mute / block-external read |
| `open_incidents` | Enterprise overview concerns |

### Operate (confirm-gated; same as UI)

| Tool | Purpose |
|------|---------|
| `create_task` | Create from pipeline (**does not start**); pass `initial_input_json` after preview |
| `mute_notifications` / `unmute_notifications` | Mute notifications |
| `freeze_external_triggers` / `unfreeze_external_triggers` | Block external triggers |
| `task_rerun` | Start / queue full graph (`Idempotency-Key` supported) |
| `job_rerun` | Single-job rerun |
| `task_cancel` | Cancel task |
| `scheduler_create` | Cron / dependency plan — `cron_expression` hours are **UTC-0** (do not pass `timezone`) |
| `scheduler_patch` | Update plan (cron hours UTC-0; do not pass `timezone`) |
| `scheduler_list` | Plans; `cron_expression` is UTC-0 |
| `scheduler_delete` | Delete plan (second confirm) |
| `scheduler_skip_next` | Skip next cron/SLA fire |

Scheduler mutate tools call the internal Compose service `http://scheduler:9020` from Core (`SCHEDULER_API_URL`). That port is **not** published on prod/community Compose — only reachable on the docker network.

In-app chat: dangerous tools emit `confirm_required`; user confirms in the UI.

**MCP mutate policy (required):** dangerous tools refuse until the client passes
`arguments.confirmed=true`. Deletes also require `arguments.delete_confirmed=true`.
Clients must never silently mutate.

Log policy: tools **must not** return unbounded full logs to the model.

## Playbook mapping

- `mcp_dagychu/01-task-and-job-runs.md` → status / job-runs / `extract_job_log`
- `mcp_dagychu/02-operate-and-schedule.md` → `create_task`, mute, `task_rerun`, `scheduler_*`
