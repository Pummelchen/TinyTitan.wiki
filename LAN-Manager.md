<img src="assets/wordmark.svg" alt="TinyTitan" height="34">

# LAN Manager (`dsh-lan-manager`)

`plugins/dsh-lan-manager` is a DeepSeek Harness bundle that puts a small HTTP API
in front of a running `dsh` instance, so a *different* machine on the same network
can list what is open, send prompts, and tidy up workspaces and sessions.

It exists because a harness instance is otherwise only reachable through its
browser UI on `127.0.0.1`. When you run several — one per Mac — there is no
supported way to ask "what is running over there, and can I drive it?" without a
window and a mouse.

> [!CAUTION]
> This plugin deliberately accepts requests from other machines. Read
> [Security](#security) before enabling it, and never port-forward it to the
> public internet.

## What it does

| Capability | Endpoint |
|---|---|
| List active workspaces — the ones the web page shows | `GET /dsh-lan/workspaces` |
| List every visible session | `GET /dsh-lan/sessions` |
| List one workspace's sessions | `GET /dsh-lan/workspaces/:id/sessions` |
| Prompt one session | `POST /dsh-lan/prompt` |
| Prompt **every** active session | `POST /dsh-lan/prompt-all` |
| Archive a session | `POST /dsh-lan/sessions/:id/archive` |
| Delete a workspace | `POST /dsh-lan/workspaces/:id/delete` |
| Liveness, and where the request came from | `GET /dsh-lan/health` |

**Active means what the page shows.** A session is visible when it is not in the
harness's archive set; a workspace is active when at least one visible session
lives in it. Archiving hides a row and keeps its history — it never deletes.

## Install

```bash
dsh plugin --profile web add ./plugins/dsh-lan-manager
```

The bundle patch mounts the row, so the next `dsh web` picks it up. No `--patch`
flag is needed.

## Reaching it from another machine

Installing the plugin is not enough. `dsh web` binds loopback by default, so
nothing is listening on the network interface for the API to answer on. Bind the
harness and name the authority you will browse:

```bash
dsh --profile web --host 0.0.0.0 --trusted-host 192.168.1.10:3080
```

Then, from another machine:

```bash
curl http://192.168.1.10:3080/dsh-lan/health
```

Confirm it from the first machine too, and check the address it reports:

```bash
curl --silent http://127.0.0.1:3080/dsh-lan/health
```

## Managing a fleet

Each harness instance keeps its own workspaces and sessions — there is no shared
registry — so drive them by address.

```bash
for host in 192.168.1.10 192.168.1.11 192.168.1.12; do
  printf '%s: ' "$host"
  curl -fsS --max-time 5 "http://$host:3080/dsh-lan/workspaces" \
    | python3 -c 'import json,sys; d=json.load(sys.stdin); print(len(d["workspaces"]), "workspaces", sum(w["sessionCount"] for w in d["workspaces"]), "sessions")' \
    || echo unreachable
done
```

Ask every active session on every instance for a status line:

```bash
for host in 192.168.1.10 192.168.1.11; do
  curl -fsS -X POST "http://$host:3080/dsh-lan/prompt-all" \
    -H 'Content-Type: application/json' \
    -H "x-dsh-token: $DSH_LAN_TOKEN" \
    -d '{"prompt":"checkpoint: summarise your state in one line"}'
  echo
done
```

## Security

Three checks run in this order, and the first one happens before the request body
is read:

1. **Source address.** Allowed: loopback, the private ranges `10.0.0.0/8`,
   `172.16.0.0/12`, `192.168.0.0/16`, link-local, and `100.64.0.0/10` — the
   Tailscale range, so peers on a tailnet work without configuration.
   Everything else is refused, including any address that cannot be parsed. The
   peer address comes from the socket; `X-Forwarded-For` is deliberately **not**
   trusted, because a forwarded header is attacker-controlled and trusting it
   would let any caller claim to be loopback.
2. **Shared token**, when one is set, compared in constant time. Optional, and
   the only thing separating two machines on the same private network. Set it
   through the environment so it stays out of the patch file:

   ```bash
   export DSH_LAN_TOKEN="$(openssl rand -hex 24)"
   ```

   Clients send it in `x-dsh-token`. Without a token, anything already inside the
   allowlist may call the API.
3. **Origin**, on requests that change something. A page from an unrelated site,
   loaded in an allowlisted browser, must not be usable to drive the API.

The harness web server itself carries no TLS and no authentication of its own.
This plugin fences *its own* routes; it does not secure the UI beside them.

## Configuration

| Key | Environment | Default |
|---|---|---|
| `basePath` | `DSH_LAN_BASE_PATH` | `/dsh-lan` |
| `token` | `DSH_LAN_TOKEN` | none |
| `allowAddresses` | `DSH_LAN_ALLOW` | `[]` — extra hosts or CIDRs to admit |
| `includeEmptyWorkspaces` | — | `false` |
| `maxBodyBytes` | — | `262144` |

## Notes on what it reads

Active workspaces are derived from the **session projection**, not from the
harness workspace registry. The registry holds only the directories a user
explicitly added, while the page groups sessions by the directory each one ran
in; reading the registry would answer a different question than the one being
asked. A workspace that exists only because sessions ran there is reported with
`"registered": false` and a `null` id, and can still be addressed by path.

Prompting requires a **live agent** for the target session — one the UI has open
or is running. A session with no live agent returns `404` rather than silently
queuing work, and `prompt-all` reports that per session instead of failing the
whole request.
