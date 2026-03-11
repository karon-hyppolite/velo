# Velo

Instant PostgreSQL branching with ZFS snapshots.

Velo creates isolated PostgreSQL branches by combining `CHECKPOINT`, ZFS snapshots, and Docker-managed database instances. The result is fast cloning for development, migration testing, debugging, and recovery workflows.

## Why Velo

- Create full database branches in about 100 ms
- Keep branches isolated from each other
- Use copy-on-write storage instead of full data copies
- Reset a branch back to its parent state
- Support snapshots, WAL archiving, and point-in-time recovery

## Requirements

- Linux
- ZFS
- Docker
- Bun

## Install

```bash
npm install -g @elitan/velo
```

## Quick Start

```bash
# Create a project with a default main branch
velo project create demo

# Create a branch from demo/main
velo branch create demo/dev

# See projects and branches
velo status

# Reset demo/dev back to demo/main
velo branch reset demo/dev
```

Every project starts with a `main` branch. Branches are separate PostgreSQL instances with their own data directory and container lifecycle.

## One-Time Setup

Run this once on each server before using Velo:

```bash
sudo velo setup
velo doctor
```

`velo setup` prepares permissions for ZFS and Docker, creates the local Velo group, and configures the minimum mount and unmount access needed for Linux.

## Common Commands

### Projects

```bash
velo project create myapp
velo project create myapp --pg-version 14
velo project create vectordb --image ankane/pgvector:17

velo project list
velo project get myapp
velo project delete myapp --force
```

### Branches

```bash
velo branch create myapp/dev
velo branch create myapp/feature --parent myapp/dev

velo branch list
velo branch list myapp
velo branch get myapp/dev
velo branch password myapp/dev

velo branch start myapp/dev
velo branch stop myapp/dev
velo branch restart myapp/dev
velo branch reset myapp/dev
velo branch delete myapp/dev
```

### Snapshots

```bash
velo snapshot create myapp/main --label before-migration
velo snapshot list
velo snapshot list myapp/main
velo snapshot delete <snapshot-id>
velo snapshot cleanup myapp/main --days 30
velo snapshot cleanup --all --days 30 --dry-run
```

### Point-In-Time Recovery

```bash
velo branch create myapp/recovered --pitr "2025-10-07T14:30:00Z"
velo branch create myapp/recovered --pitr "2 hours ago"
velo branch create myapp/recovered --parent myapp/dev --pitr "1 hour ago"
```

### WAL Archive

```bash
velo wal info
velo wal info myapp/main
velo wal cleanup myapp/main --days 7
velo wal cleanup myapp/main --days 7 --dry-run
```

### Diagnostics

```bash
velo doctor
velo status
```

## How It Works

1. Velo runs `CHECKPOINT` on the source branch.
2. ZFS creates a snapshot of the data directory.
3. Velo clones the snapshot into a new dataset.
4. Docker starts a PostgreSQL container on top of that cloned dataset.

Unchanged blocks are shared through copy-on-write, so new branches stay small until data diverges.

## Operational Notes

- Branch creation is fast, but PostgreSQL startup still takes a few seconds.
- Branch reset recreates the branch from its parent and restarts the container.
- PITR depends on having a snapshot before the target recovery time.
- WAL archives grow over time and should be cleaned up.
- Credentials are stored in plaintext in `~/.velo/state.json`, so the tool is intended for development and test environments.

## File Locations

- State file: `~/.velo/state.json`
- State lock: `~/.velo/state.json.lock`
- WAL archive: `~/.velo/wal-archive/<dataset>/`
- ZFS datasets: `<pool>/velo/databases/<project>-<branch>`
- Docker containers: `velo-<project>-<branch>`

## Development

```bash
bun install
bun run build
bun run dev
```

## Testing

```bash
./scripts/test.sh
./scripts/run-extended-tests.sh
./scripts/run-v1-tests.sh
./scripts/run-advanced-tests.sh
```

## Roadmap

- Project and branch rename
- Remote WAL storage
- Schema diff
- Branch promotion
- Web UI

See `TODO.md` for planned work.
