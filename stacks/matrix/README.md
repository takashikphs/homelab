# Matrix stack

## One-time setup

1. `cp .env.example .env` and replace the placeholders.
2. `cp element-config.example.json element-config.json` and set the same server name. Do this before the first start, or Docker creates a folder with that name.
3. Generate the Synapse config: `docker compose run --rm synapse generate`
4. In `data/synapse/homeserver.yaml`, replace the `database` section so Synapse uses PostgreSQL:

   ```yaml
   database:
     name: psycopg2
     args:
       user: synapse
       password: "<POSTGRES_PASSWORD>"
       database: synapse
       host: postgres
       cp_min: 5
       cp_max: 10
   ```

## Start

```bash
docker compose up -d
```

Create a user:

```bash
docker compose exec synapse register_new_matrix_user -c /data/homeserver.yaml http://localhost:8008
```
