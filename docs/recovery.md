# Recovery runbook

Automated backups are **not in place yet**, and the restore steps below have **not been tested**.

## After a reboot or power cut

1. Sign in to Windows and check that Docker Desktop has started.
2. List containers: `docker ps -a`
3. Services use `restart: unless-stopped`, so they should return once Docker is up. Containers that were stopped by hand stay stopped.
4. For any stack that is down, in its folder: `docker compose up -d`
5. Check the native services in `services.msc` (Plex).

## One stack is failing

```bash
docker compose ps
docker compose logs --tail 100
docker compose restart
```

Do not use `docker compose down -v` or `docker volume prune`: both can delete data.

## Manual backup (per stack)

1. `docker compose stop`
2. Copy the stack folder (including `.env` and `data/`) to a separate drive. Keep it private and out of git.
3. `docker compose start`

The Matrix database is in a named volume, not in the folder. Dump it while it is running:

```bash
docker compose exec -T postgres pg_dump -U synapse -Fc -f /tmp/synapse.dump synapse
docker compose cp postgres:/tmp/synapse.dump ./synapse.dump
```

## Restore (untested)

1. Put the stack folder back, including `.env` and `data/`.
2. Matrix only: start the database alone, then load the dump.

   ```bash
   docker compose up -d postgres
   docker compose cp ./synapse.dump postgres:/tmp/synapse.dump
   docker compose exec -T postgres pg_restore -U synapse -d synapse --clean --if-exists /tmp/synapse.dump
   ```

3. `docker compose up -d`
