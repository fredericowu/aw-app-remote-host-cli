# Remote Host CLI MCP server

A standalone stdio MCP server that talks to **aw-backend** (the control
plane, `AW_BACKEND_URL` — default `http://127.0.0.1:9025`), not the local
aw-workspace API. It authenticates as this workspace using its own
`AW_WORKSPACE_HOST_TOKEN` — see [`../docs/backend-auth.md`](../docs/backend-auth.md)
for the full pattern and why it's scoped to only this account's own linked
hosts.

## Requirements

```
pip install httpx
```

## Configuration

| Env var | Required | Default | Purpose |
|---|---|---|---|
| `AW_BACKEND_URL` | no | `http://127.0.0.1:9025` | Base URL of aw-backend. |
| `AW_WORKSPACE` | yes | — | This workspace's slug. |
| `AW_WORKSPACE_HOST_TOKEN` | yes | — | This workspace's `awlk_` host credential. |

Inside a real aw-workspace container all three are already set (the same
ones `src/apps/registry_client.py` reads) — no extra config needed there.

## Run

```bash
AW_WORKSPACE=<your-workspace-slug> \
AW_WORKSPACE_HOST_TOKEN=<your awlk_ token> \
python -m mcp_server.server
```

Wire it into an MCP client's config as a stdio server:

```json
{
  "mcpServers": {
    "aw-app-remote-host-cli": {
      "type": "stdio",
      "command": "python",
      "args": ["-m", "mcp_server.server"],
      "cwd": "/path/to/aw-app-remote-host-cli",
      "env": {
        "AW_WORKSPACE": "your-workspace-slug",
        "AW_WORKSPACE_HOST_TOKEN": "..."
      }
    }
  }
}
```

## Tools

- `remote_host_status` — hostname / connected / last_seen_at.
- `remote_host_exec_start` — start a shell command, returns a `job_id`.
- `remote_host_exec_status` — check a job's status.
- `remote_host_exec_wait` — block until a job finishes.
- `remote_host_exec_kill` — kill a running job.
- `remote_host_list_processes` — list processes started via exec.

File transfer — all streaming and sha256-verified end to end, which is why
they exist instead of `cat`/`base64` over `remote_host_exec_run`:

- `remote_host_read_file` — read a file's content inline (≤8 MB; returns
  `encoding: utf-8` for text, `base64` for binary).
- `remote_host_write_file` — write content to a file, creating parents.
- `remote_host_upload_file` — stream a local file to the host.
- `remote_host_download_file` — stream a host file to local disk.
- `remote_host_list_directory` — list a directory.
- `remote_host_stat` — exists / size / mode / mtime (+ optional sha256).
- `remote_host_mkdir` — create a directory and its parents.
- `remote_host_delete` — delete a file, or a directory with `recursive`.

Egress / VPN (exit gate) — see the skill's "Egress and VPN" section:

- `remote_host_mesh_status` — mesh state of every host: eligibility, `offers_exit`, reason when unreported.
- `remote_host_public_ip` — egress IP of this workspace's host or a named host.
- `remote_host_exit_gate_select` — route a host through an exit-gate node (`plan: true` previews).
- `remote_host_exit_gate_clear` — stop routing a host through a gate.
- `remote_host_exit_offer` — advertise + approve a host as a gate (`acknowledge_warning` for hosts with a warning).
- `remote_host_exit_offer_withdraw` — withdraw the offer.

Backend refusals come back as error text plus the backend's JSON body
(`refused`, `needs_acknowledgement`, ...). A timeout on a mutating tool means
the outcome is unknown: re-read mesh status and public IP.
