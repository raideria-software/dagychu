# Project setup: groups, config files, connection

## Two config layers

| File | Location | Purpose |
|------|----------|---------|
| `dagychu-instance.yaml` | Deployment root (next to `.env`, compose file) | Instance: bootstrap cron, monitoring tabs, `external_api`, onboarding — **no secrets** |
| `dagychu-config.yaml` | **Each pipeline group root** | Project runtime: Python version, deps, volumes — **per group** |

**Never** place `dagychu-instance.yaml` inside a pipeline group root.

## PIPELINE_YAML_DIRS

Comma-separated `group=root` tokens in `.env`:

```bash
PIPELINE_YAML_DIRS=default=.,dagychu_system=repo:system/dagychu_system
```

| Token | Meaning |
|-------|---------|
| `default=.` | Group `default`, root = `RUNTIME_ROOT` (`/srv/runtime` in compose) |
| `myproj=app` | Group `myproj`, root = `RUNTIME_ROOT/app` → YAML in `app/pipelines/` |
| `demo=repo:examples` | Group `demo`, root = bundled examples in the image |

Each group root **must** contain `pipelines/*.yaml`. Job `path:` is relative to **group root**, not `pipelines/`.

`repo:` prefix = path from the application image root.

### JOB_APP_ROOT

Directory on `PYTHONPATH` for `import jobs....`. Defaults to `RUNTIME_ROOT`. Set explicitly when jobs live in a subfolder:

```bash
JOB_APP_ROOT=/srv/runtime/app
PIPELINE_YAML_DIRS=default=app
```

Align `path:` in YAML with this layout.

## Directory template & Code Placement (Git / CI/CD)

The starter project folders created by `install.sh` (`runtime/development` and `runtime/production`) are **recommendations / starter layouts**. You can organize your code, configure automated CI/CD deployment, or run `git pull` directly into these folders or into dedicated project subdirectories.

### Project Layout

```text
runtime/                          # mounted into containers → /srv/runtime
  development/                    # or your custom project repo: e.g. runtime/my_analytics/
    dagychu-config.yaml           # [REQUIRED] Project runtime config (Python, deps, volumes)
    requirements.txt              # Project Python packages
    pipelines/                    # [REQUIRED] Pipeline DAG definitions (*.yaml)
      orders_workflow.yaml
    jobs/                         # Job scripts (or domain folders)
      analytics/
        extract_orders/
          latest/
            main.py
            model.yaml
```

### Essential Requirements for Any Project:
1. **`dagychu-config.yaml`** at the project group root (copied and adapted from `examples/dagychu-config.yaml`).
2. **`pipelines/`** directory containing YAML files describing pipeline DAGs (see `skills/dagychu/pipeline-yaml.md`).
3. **Job code tree**: Python scripts / packages referenced in `path:` fields inside `pipelines/*.yaml`.
4. **Registration in `.env`**: ensure `PIPELINE_YAML_DIRS` has `<group_name>=<relative_dir>` and run `./reload-projects.sh` if adding a new group.
5. **Connection in UI**: open **Administration → Projects**, click **Refresh validation**, and click **Connect**.

---

## First project walkthrough (Step-by-Step)

1. **Create/choose folder**: `mkdir -p runtime/my_project` (or use `runtime/development` / `runtime/production`).
2. **Sync repository**: `git clone <repo-url> runtime/my_project` or configure CI/CD / `git pull`.
3. **Create `dagychu-config.yaml`**: configure Python version (`stack.python: "3.12"`), dependencies path (`requirements.txt` or `pyproject.toml`), and mount volumes.
4. **Create `pipelines/` & author YAML**: add `runtime/my_project/pipelines/my_workflow.yaml` defining the job dependency graph (see [pipeline-yaml.md](pipeline-yaml.md)).
5. **Register in `.env` & reload**: add `my_project=my_project` to `PIPELINE_YAML_DIRS` in `.env` and run `./reload-projects.sh`.
6. **Validate and Connect in UI**: navigate to **Administration → Projects**, click **Refresh validation** → **Connect**.
7. **View Pipelines**: open the **Pipelines** tab in UI to see the synced pipeline DAG.
8. **Create Task & Schedule**: click **Create task** to trigger an execution, then configure automated triggers in **Scheduler → New plan**.

---

## dagychu-config.yaml

```yaml
dagychu_config_version: 1
stack:
  python: "3.12"    # 3.10 | 3.11 | 3.12 | 3.13 — exactly one
  bash: false
dependencies:
  python:
    # Option A: Standard pip requirements
    - type: requirements
      path: requirements.txt

    # Option B: Poetry pyproject.toml
    # - type: poetry
    #   path: pyproject.toml
volumes:
  external:
    scratch:
      host_path: /tmp/dagychu-myproject
      permission: read_write
```

When `JOB_EXECUTOR=docker`:

- Core builds a **per-group image** from this file on Connect.
- Project dir mounted **read-only** at `/workspace` — writes via `volumes.external` (`read_write`) or `/tmp` inside container.
- Docker socket must be available on api/worker (see **Settings → Documentation → Operations**).

## Connect project (Admin → Projects)

1. Ensure `dagychu-config.yaml` exists at group root.
2. Fix validation errors shown in UI (Python version, requirements path, unsafe volume paths).
3. **Refresh validation**.
4. **Connect** — triggers runtime image build when using docker executor.
5. If `execution.project_execution_gate_enabled: true` in `dagychu-instance.yaml` (legacy env `PROJECT_EXECUTION_GATE_ENABLED`), disconnected/invalid groups **cannot run tasks**.

Platform group `dagychu_system` ships in the image; connect once after install. Do not bind-mount empty `./system` over `/srv/system`.

## Git project source (3.6.1+)

Instead of (or in addition to) host-side `git pull`, configure **Git source** on the project in **Administration → Projects**:

| Setting | Meaning |
|---------|---------|
| URL + branch | Remote repository tip to track |
| Path in repo | Optional monorepo subdirectory with `dagychu-config.yaml` + `pipelines/` |
| Poll interval (seconds) | How often Dagychu checks for a new tip (min 30, default 60) |
| Apply policy | `manual` (badge only), `idle` (apply when no RUNNING/QUEUED), `drain` (finish active then apply) |
| Credential | Write-only PAT/token; never shown again |

Flow: poll tip → **Update available** when `last_seen_sha ≠ applied_sha` → **Apply** checkouts the pinned SHA into `RUNTIME_ROOT/<group>`, then validate / rebuild image. Disk/`PIPELINE_YAML_DIRS` projects remain supported (`source_kind=disk`).

Agent/MCP tools: `get_project_git_source`, `set_project_git_source`, `project_git_sync_check`, `project_git_sync_apply` (mutating calls need `confirmed=true`).

## Secret files (3.6.1+)

For credentials that jobs read as **files** (not env vars):

1. **Administration → Projects → Secret files** → **Add**: name, relative **mount path** (e.g. `secrets/sa.json`), upload content.
2. Content is encrypted (same key family as runtime vars); UI/API never reveal it — only Replace / Edit path / Delete.
3. On each job start Dagychu materializes the file at `mount_path` under the project workspace (mode `0600`, ephemeral to the run).

Use **Project runtime variables** for scalar env secrets; use **Secret files** when code does `open("…")`.

Agent/MCP: `list_project_secret_files`, `upsert_project_secret_file`, `delete_project_secret_file` (no content in list responses; mutations need confirm).

## Disk sync

API upserts pipeline YAML from disk on startup and every `PIPELINE_DISK_SYNC_INTERVAL_SECONDS` (default 30; `0` = disabled).

- **Adding/editing YAML** → wait for sync or restart `api`.
- **Deleting YAML** does **not** remove DB row — clean stale names in UI if needed.
- **Python job code** → picked up on next run from volume; no DB sync.
- **Git Apply** also refreshes the tree; prefer Apply (or idle/drain policy) over ad-hoc host pulls when `source_kind=git`.

## Deploying changes

1. Prefer **Git source Apply** (or CI push to the tracked branch) so SHA is pinned.
2. Or deploy snapshot to server `runtime/` (rsync / host git pull) for `source_kind=disk`.
3. Validate + connect project after config changes.
4. Create/rerun task to test. Do not store secrets in the git tree — use Secret files / runtime variables.

## Instance bootstrap (optional)

`dagychu-instance.yaml` → `bootstrap:` ensures Overview monitoring pipeline + scheduler exist. Template: `dagychu-instance.template.yaml` in the client package.
