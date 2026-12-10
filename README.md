# Homelab

Sanitised Docker Compose stacks from my home server: a small Lenovo PC running Windows 11, WSL2 and Docker Desktop.

These files are cleaned copies. Addresses, names and secrets are replaced with placeholders, and ports are bound to `127.0.0.1` by default. The cleaned versions pass `docker compose config` but have not yet been started from a fresh clone.

## Architecture

```mermaid
flowchart TB
    user([Browser])
    subgraph host[Windows 11 mini PC]
        subgraph native[Native Windows services]
            media[Plex]
        end
        subgraph docker[Docker Desktop on WSL2]
            mealie[Mealie<br/>SQLite]
            bookstack[BookStack] --> mariadb[(MariaDB)]
            other[Other containers<br/>not in this repo]
        end
    end
    user --> mealie
    user --> bookstack
    user --> media
```

## Stacks

| Folder | Services | Purpose |
|---|---|---|
| [stacks/mealie](stacks/mealie) | Mealie | Recipe manager |
| [stacks/bookstack](stacks/bookstack) | BookStack, MariaDB | Knowledge base |
| [stacks/matrix](stacks/matrix) | Synapse, PostgreSQL, Element | Self-hosted chat, kept for research and reference (not currently running) |

Plex runs as a native Windows service, so there is no container for it here.

## Start a stack

Requires Docker with Compose v2.

```bash
cd stacks/mealie
cp .env.example .env    # then edit .env and replace every placeholder
docker compose up -d
```

BookStack works the same way. Matrix needs a one-time setup first: see [stacks/matrix/README.md](stacks/matrix/README.md).

## AI staff

How I use Claude Code agents to look after this server: [docs/ai-staff.md](docs/ai-staff.md).

## Recovery

See [docs/recovery.md](docs/recovery.md).

## Roadmap

- Automated backups with tested restores (not in place yet)
- Pin the image versions that currently follow `latest`

## Licence

MIT, see [LICENSE](LICENSE).
