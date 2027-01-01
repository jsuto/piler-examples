# Multi-node, multi-tenant piler 2

A piler enterprise deployment for many tenants on several hosts: one master
node and any number of worker nodes, the emails stored in S3-compatible
object storage. It follows the conventions of the
[single-node example](../single-node/).

The `.env` files have piler-ee 2.4.4, piler-smtp 1.1.13 and scanner 1.4.4.
piler-ee 2.4.4 is tested with MariaDB 13.1 and Manticore 32.1.3, one master
and two workers.

## The layout

```
        the tenants' mail servers (journaling)
               │ SMTP :25            │ SMTP :25
        ┌──────▼───────┐      ┌──────▼───────┐
        │   worker0    │      │   worker1    │ ...   piler-smtp, piler, s3uploader,
        │              │      │              │       MariaDB, Manticore, piler-ui
        └──┬────────▲──┘      └──┬────────▲──┘
   emails  │        │ :3000 API  │        │ :9312 index
           ▼        └─────┬──────┴────────┘
   ┌──────────────┐ ┌─────┴────────────────┐
   │  S3 storage  │ │        master        │  piler-ui, MariaDB,
   │ bucket/tenant│ │ :3306, :9307 for the │  Manticore (distributed),
   └──────────────┘ │ workers' rule sync   │  Traefik
                    └─────────▲────────────┘
                              │ :443
                       users, REST API
```

- **Workers** receive the emails, archive them to S3 and index them in
  their own MariaDB and Manticore. Each keeps the emails it archived. Add
  workers as the mail volume grows.
- **The master** runs the web UI and the REST API of every tenant. It stores
  no email: its distributed Manticore tables query the workers' indexes, and
  it fetches the messages from the workers' piler-ui.

The two directories are one compose project each: copy `master/` to the
master host and `worker/` to every worker host.

## Network

The nodes talk to each other on a **private network** (a VLAN, a cloud
private network, or WireGuard between the hosts). This traffic is not
encrypted and not authenticated beyond the database passwords, so these
ports must never be reachable from the internet. Each node publishes them
only on its `PRIVATE_IP`.

| Port | On | From | What |
|---|---|---|---|
| 443 | master | users | web UI, REST API (Traefik) |
| 25 | workers | the tenants' mail servers | piler-smtp |
| 3000 | workers | master | the worker's piler-ui: search results, messages |
| 9312 | workers | master | the worker's Manticore, for the distributed tables |
| 3306 | master | workers | MariaDB: the workers copy the tenants' rules hourly |
| 9307 | master | workers | Manticore read-only: the workers copy the categories |

Restrict port 25 to the mail servers sending to piler (firewall, or
`smtp_access_list` in `piler.conf`), especially when envelope files are
enabled.

## Before you start

- **Hosts and names.** One host for the master and one per worker, with
  Docker and the compose plugin. Each node needs a name the others resolve
  to its private address, e.g. `master.example.internal`,
  `worker0.example.internal`.
- **A license per node.** The master's license and one per worker, each
  with its own server id (`00`, `01`, ...). piler-smtp accepts only the
  recipients `@<the hostname of its license>`, so a worker's archive
  addresses are `<tenant>@<that hostname>`: ask for the worker licenses with
  the names the mail servers will send to.
- **The encryption key**, the same on every node:

  ```
  dd if=/dev/urandom bs=64 count=1 of=piler.key
  ```

  Keep a copy outside the deployment: without it the archive can't be read.
- **S3 storage** with an access key. piler stores the emails of a tenant
  in the bucket `S3_BUCKET_PREFIX` + tenant id. **s3uploader doesn't create
  buckets**: create the bucket before the tenant's first email (see
  [Adding a tenant](#adding-a-tenant)). No S3 service yet? See
  [S3 storage](#s3-storage).
- **Secrets that must match**: the MariaDB `piler` password (the workers
  log in to the master's database with it), `JWT_SECRET` (the master passes
  the user's token to the workers) and `IMAP_ENCRYPT_KEY`. Replace every
  `changeme` value of the `.env` files with a random one, e.g.
  `openssl rand -hex 32`: piler-ui warns about a `JWT_SECRET` left at the
  example value (2.2.5).

## S3 storage

Any S3-compatible service works: your cloud provider's, a storage
appliance, or one you run yourself. MinIO no longer publishes images or
maintains its community edition. Two self-hosted options we test piler
with:

| | [RustFS](https://rustfs.com/) | [Versity S3 Gateway](https://www.versity.com/products/versitygw/) |
|---|---|---|
| What it is | An object store: its own data format, erasure coding, healing | An S3 API over a directory of a filesystem, every object a plain file |
| Durability | Its own, across disks or nodes | The filesystem's (ZFS, RAID, your backups) |
| Backup | With S3 tools (replication, `mc mirror`) | Your existing filesystem backup |
| Object lock, versioning | Built in | Versioning experimental (`--versioning-dir`), metadata in extended attributes |
| Web console | Yes | No |
| Maturity | 1.0 since September 2026, a MinIO replacement | Years of releases, backed by Versity Software |
| License | Apache 2.0 | Apache 2.0 |

Pick RustFS for a standalone S3 server, the closest to MinIO. Pick the
Versity gateway when you already have a filesystem you trust and back up.
Both have amd64 and arm64 images.

The worker's compose file has an optional RustFS service (the `s3`
profile), for a test or for a worker that keeps its emails in its own
storage:

```
docker volume create piler_rustfs
docker compose --profile s3 up -d --wait
```

with `S3_ENDPOINT=rustfs:9000` and `S3_USE_SSL=false` in `.env`; the
access key is `S3_ACCESS_KEY` / `S3_SECRET_KEY`. Create the buckets from a
host on the private network, e.g. with the MinIO client:

```
mc alias set worker0 http://worker0.example.internal:9000 <access key> <secret key>
mc mb worker0/<S3_BUCKET_PREFIX><tenant id>
```

For many workers, run the S3 service on its own hosts instead, and point
every worker to it.

## Set up the master

On the master host, in the `master/` directory:

1. Copy `piler.key` and the master's license (`license.jwt`) here.
2. Edit `.env`: `PRIVATE_IP`, `PILER_HOSTNAME`, the workers in `WORKERS`
   and `MANTICORE_WORKERS` in the order of their server id, the passwords
   and secrets, `ACME_EMAIL`.
3. Edit `piler.env` (UI settings, smarthost for restores) and
   `traefik-dynamic.yaml` (your hostnames).
4. Create the volumes and start it:

   ```
   for v in piler_db piler_manticore piler_tenant piler_traefik; do docker volume create $v; done
   docker compose up -d --wait
   ```

## Set up a worker

On every worker host, in a copy of the `worker/` directory:

1. Copy `piler.key` and the worker's own license (`license.jwt`).

2. Edit `.env`: `WORKER_NAME`, `PRIVATE_IP`, `MASTER_HOST`, the passwords
   and secrets, the S3 settings.
3. Create the volumes and start it:

   ```
   for v in piler_db piler_manticore piler_tmp piler_store piler_astore piler_s3 piler_tenant piler_error; do docker volume create $v; done
   docker compose up -d --wait
   ```

   `--wait` returns when every service of the node is healthy, or says
   which one isn't (`docker compose ps` shows it later too).

Start the workers before the master: at startup the master checks the
index through the workers, and only logs a warning if it can't reach them.

## Adding a tenant

A tenant is created on **every node**: the master and each worker, with
the same tenant id, domain and `gui_url`.

1. **Create the bucket** `S3_BUCKET_PREFIX` + tenant id in your S3 storage.
2. **Add the tenant on the master** (admin UI, or the REST API), then on
   **each worker** through its piler-ui on port 3000:

   ```
   TOKEN=$(curl -s -X POST -H "Host: worker0.example.internal" -H 'Content-Type: application/json' \
      -d '{"username":"admin@local","password":"<admin password>"}' \
      http://worker0.example.internal:3000/auth/login | jq -r .access_token)

   curl -s -X POST -H "Host: worker0.example.internal" -H "Authorization: Bearer $TOKEN" \
      -H 'Content-Type: application/json' \
      -d '{"tenant_id":"customer1", "domain":"customer1.com", "gui_url":"customer1.archive.example.com",
           "admin_password":"<tenant admin password>", "archive_address":"customer1@worker0.example.internal",
           "enable_purge":1, "retention_days":3650, "settings_json":"{}"}' \
      http://worker0.example.internal:3000/api/v1/admin/tenant/add
   ```

3. The databases and indexes are created by cron within 15 minutes, or at
   once on each node:

   ```
   docker compose exec piler su piler -c /usr/libexec/piler/create-tenant.sh
   ```

4. **Add a Traefik router** for the tenant's `gui_url` in
   `traefik-dynamic.yaml` on the master.
5. **Point the tenant's journaling** at `customer1@worker0.example.internal`
   (and the other workers, if the mail is spread among them). piler-smtp
   accepts the emails of a tenant once its store directory exists on that
   worker, after step 3.
6. **Create the users.** The tenant's `admin@local` administers the tenant
   but can't search email: add auditors, or let the users log in with LDAP,
   Entra ID, IMAP etc.

If emails arrived before the bucket existed, s3uploader moved them to its
error directory. Create the bucket, then move them back on that worker:

```
docker compose exec s3uploader sh -c 'mv /var/piler/error/*.m /var/piler/s3/0/'
```

## Adding a worker

1. Set up the new worker as above, with a license with the next server id.
2. Add the tenants on it (step 2 and 3 of [Adding a tenant](#adding-a-tenant)).
3. On the master, append it to `WORKERS` and `MANTICORE_WORKERS` in `.env`
   (keep the order of the server ids), and recreate the containers:

   ```
   docker compose up -d
   ```

4. Recreate the distributed tables of every tenant on the master, so they
   query the new worker too. From 2.2.5:

   ```
   docker compose exec piler /usr/libexec/piler/recreate-distributed-tables.sh manticore --all
   ```

   It recreates only the distributed tables (`_audit` and `_cat1` hold
   data), refuses a table that isn't distributed, and skips a tenant not
   created on the master yet. `--dry-run` prints the statements. Searches
   fail for a moment while a tenant's tables are recreated.

   Before 2.2.5:

   ```
   docker compose exec piler sh -c '
   for t in piler $(mariadb --defaults-file=/etc/piler/.my.cnf -N piler -e "select tenant_id from tenant_settings where tenant_id != \"piler\""); do
      for s in "" _tag1 _note1 _embeddings; do echo "DROP TABLE IF EXISTS ${t}${s};"; done
      /usr/libexec/piler/print-master-node-index.sh "$t" | grep distributed
   done | mariadb -h manticore -P9306'
   ```

## PDF export and Office preview

The PDF export of emails and the preview of Office attachments (piler-ee
2.4.4 or later) need Gotenberg, on the master and on every worker: a
worker converts the attachments of its own emails. The two Gotenberg
containers are in both `docker-compose.yaml` files, and start only when
you turn them on, on each node:

1. In `.env`: `COMPOSE_PROFILES=gotenberg` and `VALKEY_MAXMEMORY=192mb`
   (the preview's PDF cache, `ATTACHMENT_PREVIEW_CACHE_SIZE`, 64 MiB by
   default, is in each node's Valkey: raise it by as much).
2. In `piler.env`: uncomment `GOTENBERG_ADDR` and `GOTENBERG_OFFICE_ADDR`,
   or only the one you need.
3. `docker compose up -d --force-recreate cache piler-ui`.

There are two on purpose: the Office one parses untrusted files with
LibreOffice, so it runs alone, with outbound fetches denied, without
volumes or secrets, on a network only piler-ui reaches. See
[GOTENBERG_ADDR](https://docs.mailpiler.com/piler-ee-fiber/fiber-ui-config-options/#gotenberg_addr)
and [GOTENBERG_OFFICE_ADDR](https://docs.mailpiler.com/piler-ee-fiber/fiber-ui-config-options/#gotenberg_office_addr).

## Monitoring

See the [monitoring example](../../monitoring/): scrape the master's
piler-ui and every worker's piler-ui (port 3000 on the private network),
the tenant metrics come from the workers. `ALLOWED_CIDRS` (worker `.env`,
master `piler.env`) must include the scraper's address.

## Upgrading

Upgrade the workers first, one at a time, then the master. On each node,
in its directory:

```
piler-upgrade.sh 2.4.4
```

It shows the [upgrade notes](https://docs.mailpiler.com/piler-ee-fiber/upgrade/)
of every release since the node's version and asks before it does
anything; on the master it asks if the workers are upgraded. Then it pulls
the new images, dumps the node's database and copies `.env` into
`backups/`, sets `PILER_VERSION` in `.env` (`--smtp` and `--scanner` the
other versions of a worker), and starts the new containers and waits until
they're healthy. Without an argument it shows the node's versions and the
newer releases.

`piler-upgrade.sh` is in `scripts/` of this repository. On a host with a
copy of the example only, download it:
`curl -fsSLO https://raw.githubusercontent.com/jsuto/piler-examples/master/scripts/piler-upgrade.sh && chmod +x piler-upgrade.sh`

A worker with the RustFS service: put `COMPOSE_PROFILES=s3` into its
`.env`, so every `docker compose` command (the script's too) includes it.

By hand: set `PILER_VERSION` in `.env`, then `docker compose pull` and
`docker compose up -d --wait`.

MariaDB is 13.1 now (it was 12.0.2). With the new `docker-compose.yaml`,
upgrade MariaDB on its own on each node, before `piler-upgrade.sh`:

1. Make a backup (`piler-backup.sh`), and keep the old
   `docker-compose.yaml`.
2. `docker compose up -d --wait mysql`: it starts 13.1 on the existing data
   and upgrades the system tables (`MARIADB_AUTO_UPGRADE`).
3. Then upgrade piler-ee with `piler-upgrade.sh 2.4.4`.

In this order the dump `piler-upgrade.sh` makes is of 13.1. A full dump of
12.0.2 can't be loaded into 13.1 (`Column count of mysql.proc is wrong`): to
go back to one, load it into an empty 12.0.2, with the old
`docker-compose.yaml`. `piler-backup.sh restore` does that by itself, it
restores the `docker-compose.yaml` of the backup too.

A worker's `docker-compose.yaml` doesn't mount `license.pub` any more: it needs
piler-smtp 1.1.13 or later, an older one doesn't start without the file. Set
`PILER_SMTP_VERSION` in `.env` before you take the new `docker-compose.yaml`.

A master set up before traefik got its fixed address (172.31.251.10) has
`TRUSTED_PROXIES=172.16.0.0/12` in `piler.env`: set it to `172.31.251.10`.
The next `docker compose up -d` recreates the `piler-master` network with
its fixed subnet.

A worker set up before the `piler_error` volume keeps its error directory
in the containers, and loses it when they are recreated. Before the
upgrade, check it's empty (`docker compose exec piler ls /var/piler/error`,
the same for `s3uploader`), move what's there back for processing, then
`docker volume create piler_error`.

## Backup

Run `scripts/piler-backup.sh` of this repository on every node, the master
too, in the node's directory: see
[Backup](../single-node/README.md#backup) of the single node, the settings
in `.env` are the same. Each node is a host in the repository, so all the
nodes can use one repository. `install-cron` takes a time
(`install-cron 03:15`): spread the nodes. With one repository, set
`BACKUP_MAINTENANCE=no` in `.env` on every node but one: that one frees the
space of the removed backups and checks the repository on Sundays.

The emails a worker keeps in S3 are not in the backup: protect the buckets
with your object storage's versioning or replication.

## Notes

- The `aaaaa` database is a placeholder, and it's required: the MariaDB
  image needs a database to start, but it can't be piler's. The piler
  container creates the `piler` database (and those of the tenants) only
  when it doesn't exist yet. Leave it as it is.
- To make the MariaDB data encrypted at rest, see `ENCRYPTED_SQL` and the
  [multiple-nodes example](../../archive/docker/multiple-nodes-with-multitenancy/install.sh).
