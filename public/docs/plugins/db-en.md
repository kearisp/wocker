# Database Plugin

## Commands

```shell
ws db [instance] [-p <provider>] [-d <database>]
ws db:create [instance] [-p <provider>] [-u <user>] [--password <password>] [--root-password <password>] [-h <host>] [--port <port>] [-s <storage>] [-i <image>] [-v <volume>] [--container-port <port>]
ws db:upgrade [instance] [-p <provider>] [-s <storage>] [-v <volume>] [-i <image>] [--container-port <port>] [--password <password>]
ws db:destroy <instance> [-p <provider>] [-f|--force] [-y|--yes]
ws db:start [instance] [-p <provider>] [-r|--restart]
ws db:stop [instance] [-p <provider>]
ws db:use [instance] [-p <provider>]
ws db:ls [-p <provider>]
ws db:dump [instance] [-p <provider>] [-d <database>]
ws db:backup [instance] [-p <provider>] [-d <database>] [-f <filename>] [-D|--delete] [-y|--yes]
ws db:restore [instance] [-p <provider>] [-d <database>] [-f <filename>]
ws db:admin [tool] [--enable | --disable] [--hostname <hostname>] [--login <login>] [--password <password>] [--skip-password]
ws db:migrate [-p <provider>] [--dry-run] [--move-backups]
```

One plugin for all the database containers of your workspace. It replaces the separate `mariadb`, `pgsql`, `mongodb`, `redis`, `memcached` and `elastic` plugins. Every database type is a **provider**; an **instance** is one container (or one external server) of some provider.

| Provider    | Database      | Admin tool      | Default image                                          |
|-------------|---------------|-----------------|--------------------------------------------------------|
| `mariadb`   | MariaDB       | phpMyAdmin      | `mariadb:11.8`                                         |
| `mysql`     | MySQL         | phpMyAdmin      | `mysql:8.4`                                            |
| `pgsql`     | PostgreSQL    | pgAdmin         | `postgres:18-alpine`                                   |
| `redis`     | Redis         | Redis Commander | `redis:8.6`                                            |
| `elastic`   | Elasticsearch | Kibana          | `docker.elastic.co/elasticsearch/elasticsearch:8.15.3` |
| `memcached` | Memcached     | none            | `memcached:1.6-alpine`                                 |
| `mongodb`   | MongoDB       | mongo-express   | `mongo:8.0`                                            |

## Installation

```shell
ws plugin:install db
```

## Quick start

```shell
# 1) Create an instance (whatever is missing, such as the user, the password or the storage, it asks for)
ws db:create shop --provider mariadb

# 2) Make it the default instance (the first instance you create already is)
ws db:use shop

# 3) Start it
ws db:start

# 4) Connect with the database client
ws db

# 5) Make a backup and restore it later
ws db:backup --database shop
ws db:restore --database shop
```

## Commands

```shell
# Create, change and remove instances
ws db:create [instance] [-p <provider>]
ws db:upgrade [instance] [-i <image>] [--container-port <port>]
ws db:destroy <instance> [-f|--force] [-y|--yes]

# Lifecycle
ws db:start [instance] [-r|--restart]
ws db:stop [instance]

# List the instances, set or show the default one
ws db:ls
ws db:use [instance]

# Open the database client (mariadb, mysql, psql, redis-cli, mongosh)
ws db [instance] [-d <database>]

# Dumps, backups and restore
ws db:dump [instance] [-d <database>]
ws db:backup [instance] [-d <database>] [-f <filename>] [-D|--delete]
ws db:restore [instance] [-d <database>] [-f <filename>]

# Admin tools (phpMyAdmin, pgAdmin, Redis Commander, Kibana, mongo-express)
ws db:admin [tool] [--enable | --disable] [--hostname <hostname>]

# Move from the old per-database plugins
ws db:migrate [--dry-run] [--move-backups]
```

## Options reference

- Common to every command that takes an instance
  - `-p, --provider <provider>` — database provider. With an instance name it only checks that the instance is of that provider. Without a name it picks an instance of that provider: the default one if it is of this provider, otherwise the only one, otherwise you are asked to choose (in a terminal).

- db:create
  - `-p, --provider <provider>` — one of `mariadb`, `mysql`, `pgsql`, `redis`, `elastic`, `memcached`, `mongodb`
  - `-u, --username <user>` — database user
  - `--password <password>` — database password
  - `--root-password <password>` — root password, for the providers that have one
  - `-h, --host <host>` — external host. If `--host` is provided, the instance is treated as external: no Docker container is created, but it is still shown in the admin tool of its provider.
  - `--port <port>` — port of the external host, for the providers that need it
  - `-s, --storage <storage>` — `filesystem` (a folder in the data directory) or `volume` (a Docker volume)
  - `-i, --image <image>` — Docker image to start the instance with (e.g. `postgres:17`)
  - `-v, --volume <volume>` — name of the Docker volume
  - `--container-port <port>` — port the container exposes on the host

- db:upgrade
  - `-s, --storage <storage>` — storage type. Changing it forgets the `--volume` that was set for the old storage, and the data is not moved.
  - `-v, --volume <volume>` — volume name
  - `-i, --image <image>` — Docker image
  - `--container-port <port>` — port the container exposes on the host
  - `--password <password>` — new password, only where it is a setting of the container (Redis and Elasticsearch). Restart the instance with `ws db:start --restart` to apply it.

- db:destroy
  - `-f, --force` — destroy the default instance too
  - `-y, --yes` — do not ask for confirmation

- db:start
  - `-r, --restart` — restart the instance if it is already running

- db:ls
  - `-p, --provider <provider>` — show only the instances of this provider

- db / db:dump
  - `-d, --database <name>` — database to connect to or to dump

- db:backup
  - `-d, --database <name>` — database to back up
  - `-f, --filename <name>` — name of the backup file
  - `-D, --delete` — delete the specified backup file instead of creating one
  - `-y, --yes` — do not ask for confirmation when deleting

- db:restore
  - `-d, --database <name>` — database to restore
  - `-f, --filename <name>` — backup file to restore

- db:admin
  - `[tool]` — `phpmyadmin`, `pgadmin`, `redis-commander`, `kibana` or `mongo-express`
  - `--enable` / `--disable` — turn the tool on or off
  - `--hostname <hostname>` — hostname of the tool. Kibana and mongo-express run a container for every instance, and `{name}` in the hostname is replaced with the name of the instance.
  - `--login <login>` — login of the tool, for the tools that have one (pgAdmin)
  - `--password <password>` — password of the tool, for the tools that have one (pgAdmin)
  - `--skip-password` — do not ask for the passwords of the servers in the tool (pgAdmin)

- db:migrate
  - `-p, --provider <provider>` — migrate only the old plugin of this provider (`mysql` and `elastic` have none, so they are refused)
  - `--dry-run` — show what would be migrated without writing anything
  - `--move-backups` — move the backups of the old plugins without asking. Without a terminal and without this flag the backups are left in place.

## Notes

- Instance names are unique across all the providers: `db:create` refuses a name that an instance of any provider already has.
- There is one default instance for all the providers: the first instance that is created, until `ws db:use <instance>` makes another one the default. `ws db:use` without arguments shows it. When the `instance` argument is omitted, commands use the default instance.
- The default instance cannot be destroyed without `--force`.
- `ws db:start` creates an instance first when there is none (of the provider given with `--provider`).
- The image of an instance is always written into its config, so a new version of the plugin with another default image does not change the image of an existing instance; `db:upgrade --image` does.
- An external instance (`--host`) has no container: `db:start` refuses it, and `db:destroy` only removes it from the list. The PostgreSQL tools (`db:backup`, `db:restore`, ...) run for it in a temporary container.
- Backups are written to `<data dir>/plugins/db/backups/<instance>/<database>/<file>`, the same layout the old plugins used.
- Admin tools are separate services. phpMyAdmin, pgAdmin and Redis Commander run as one container and show the running and external instances of **every** provider that uses them, so MariaDB and MySQL instances share one phpMyAdmin. The tool is rebuilt whenever such an instance is started, stopped, destroyed or (external only) created.
- Kibana and mongo-express are connected to one server only, so they run a container for every instance. Use `{name}` in the hostname to tell them apart, and quote such a hostname in a shell: `ws db:admin kibana --enable --hostname 'logs-{name}.workspace'`.
- Default hostnames: `phpmyadmin.workspace`, `dbadmin-pgsql.workspace`, `redis-commander.workspace`, `kibana-{name}.workspace`, `mongo-express-{name}.workspace`.
- Without options `ws db:admin` asks for the settings of the tool one by one, and without the tool name it asks which tool to configure (in a terminal).
- Provider specifics:
  - **MySQL / MariaDB** — `db:upgrade --password` is refused: the user already exists in the database, so changing the setting would only stop the instance from connecting.
  - **PostgreSQL** — `db:upgrade` can change the image and the exposed port, not the storage. Postgres 18 and newer keep the data in `/var/lib/postgresql`, older ones in `/var/lib/postgresql/data`; the plugin follows the image tag.
  - **Redis** — the password is optional. Redis has no dump or backup commands. `ws db cache --database 2` opens `redis-cli` on database number 2. Data on the filesystem storage is kept in `<data dir>/db/redis/<name>`. If it is still in `<data dir>/plugins/redis/<name>`, where the old plugin and version 1.0.0 of this one kept it, `ws db:start` stops the instance (also without `--restart`), moves the data and starts it again. When both directories have data, it stops with an error and overwrites nothing.
  - **Elasticsearch** — the data is always kept in a Docker volume. With `--password` the login is `elastic`. There is no client, dump or backup; Kibana is its admin tool. The old `elastic` plugin is not migrated.
  - **Memcached** — everything is kept in memory, so there are no credentials, storage, client, dump, backup or admin tool.
  - **MongoDB** — the data is in two volumes (`wocker-mongodb-<name>` and `wocker-mongodb-config-<name>`). The user and the password are required for a local instance, and `db:upgrade --password` is refused. `db:backup` writes a `mongodump` archive (`<name>.gz`) and `db:restore` replaces the database with it. There is no `db:dump`.
- Moving from the old plugins (`mariadb`, `pgsql`, `redis`, `memcached`, `mongodb`): `ws db:migrate --dry-run` shows what would happen, `ws db:migrate` copies the configs (including the admin tool settings) without recreating containers or moving data, and asks whether to move the old backups to the new directory (`db:restore` only looks there). Containers keep their names (`<provider>-<name>.ws`), data stays in `<data dir>/db/<provider>/<name>` or in its volume, and an instance without an image gets the default image of its old plugin. The old configs are left untouched, so it is safe to run again.
- Every old plugin had a default instance of its own. The default of the first migrated plugin becomes the default instance, unless there is one already; the report names the others.
- When an old instance has a name that an instance of another provider already has, `db:migrate` asks you to choose a new name for it (suggested `<provider>-<name>`) or to skip it. A renamed instance keeps its container and its data: their old names are written into its config as `containerName` and `volume`. Such a volume is treated as a custom one, so `db:destroy` leaves it; remove it with `docker volume rm`.

> ⚠ After the migration an instance and the service of the old plugin are the same container with the same data. Don't use the commands of the old plugin to clean up its config: `ws mariadb:destroy <name>` (and `pgsql:destroy`, `redis:destroy`, `mongodb:destroy`, ...) removes the data the migrated instance uses. Remove the old plugin with `ws plugin:remove <plugin>` instead, which leaves the data in place, and don't delete `<data dir>/plugins/redis/` by hand until every Redis instance on the filesystem storage has been started with `ws db:start`: it holds the data that was not moved yet.

- Shell completion is available for the instance, provider, admin tool and database parameters.
