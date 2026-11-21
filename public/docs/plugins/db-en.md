# Database Plugin

> ℹ️ Coming soon. The `db` plugin has not been released yet, so `ws plugin:install db` will not work until it is. This page describes what it will do.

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

One plugin for all the database containers of your workspace. It is meant to replace the separate `mariadb`, `pgsql`, `mongodb`, `redis`, `memcached` and `elastic` plugins. Every database type is a **provider**; an **instance** is one container (or one external server) of some provider.

| Provider    | Database      | Admin tool      |
|-------------|---------------|-----------------|
| `mariadb`   | MariaDB       | phpMyAdmin      |
| `mysql`     | MySQL         | phpMyAdmin      |
| `pgsql`     | PostgreSQL    | pgAdmin         |
| `redis`     | Redis         | Redis Commander |
| `elastic`   | Elasticsearch | Kibana          |
| `memcached` | Memcached     | none            |
| `mongodb`   | MongoDB       | mongo-express   |

## Installation

```shell
ws plugin:install db
```

## Quick start

```shell
# 1) Create an instance (whatever is missing, such as the user, the password or the storage, it asks for)
ws db:create shop --provider mariadb

# 2) Set it as the default instance of its provider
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

# List the instances, set or show the defaults
ws db:ls
ws db:use [instance]

# Open the database client (mysql, psql, redis-cli, mongosh)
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
  - `-p, --provider <provider>` — database provider. Instance names are unique within a provider, not across providers, so pass it when two providers have an instance with the same name.

- db:create
  - `-p, --provider <provider>` — one of `mariadb`, `mysql`, `pgsql`, `redis`, `elastic`, `memcached`, `mongodb`
  - `-u, --username <user>` — database user
  - `--password <password>` — database password
  - `--root-password <password>` — root password, for the providers that have one
  - `-h, --host <host>` — external host. If `--host` is provided, the instance is treated as external: no Docker container is created, but it is still shown in the admin tool of its provider.
  - `--port <port>` — port of the external host, for the providers that need it (PostgreSQL)
  - `-s, --storage <storage>` — `filesystem` (a folder in the data directory) or `volume` (a Docker volume)
  - `-i, --image <image>` — Docker image to start the instance with (e.g. `postgres:17`)
  - `-v, --volume <volume>` — name of the Docker volume
  - `--container-port <port>` — port the container exposes on the host

- db:upgrade
  - `-s, --storage <storage>` — storage type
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
  - `-p, --provider <provider>` — migrate only the old plugin of this provider
  - `--dry-run` — show what would be migrated without writing anything
  - `--move-backups` — move the backups of the old plugins without asking

## Notes

- When the `instance` argument is omitted, commands use the default instance of the provider. The default is kept per provider and is set with `ws db:use <instance>`; `ws db:use` without arguments shows the current defaults. If several providers have a default instance, pass the instance name or `--provider`.
- The default instance cannot be destroyed without `--force`.
- `ws db:start` without any instance creates one first.
- An external instance (`--host`) has no container: `db:start` refuses it, and `db:destroy` only removes it from the list. The PostgreSQL tools (`db:backup`, `db:restore`, ...) run for it in a temporary container.
- Backups are written to `<data dir>/plugins/db/backups/<instance>/<database>/<file>`, the same layout the old plugins used. Two providers that have an instance with the same name share one directory, so give such instances different names if you keep backups of both.
- Admin tools are separate services. phpMyAdmin, pgAdmin and Redis Commander run as one container and show the running and external instances of **every** provider that uses them, so MariaDB and MySQL instances share one phpMyAdmin. The tool is rebuilt whenever such an instance is started, stopped, destroyed or (external only) created.
- Kibana and mongo-express are connected to one server only, so they run a container for every instance. Use `{name}` in the hostname to tell them apart, and quote such a hostname in a shell: `ws db:admin kibana --enable --hostname 'logs-{name}.workspace'`.
- Default hostnames: `phpmyadmin.workspace`, `dbadmin-pgsql.workspace`, `redis-commander.workspace`, `kibana-{name}.workspace`, `mongo-express-{name}.workspace`.
- Without options `ws db:admin` asks for the settings of the tool one by one, and without the tool name it asks which tool to configure (in a terminal).
- Provider specifics:
  - **MySQL / MariaDB** — `db:upgrade --password` is refused: the user already exists in the database, so changing the setting would only stop the instance from connecting.
  - **PostgreSQL** — `db:upgrade` can change the image and the exposed port, not the storage.
  - **Redis** — the password is optional. Redis has no dump or backup commands. `ws db cache --database 2` opens `redis-cli` on database number 2.
  - **Elasticsearch** — the data is always kept in a Docker volume. With `--password` the login is `elastic`. There is no client, dump or backup; Kibana is its admin tool.
  - **Memcached** — everything is kept in memory, so there are no credentials, storage, client, dump, backup or admin tool.
  - **MongoDB** — the user and the password are required for a local instance. `db:backup` writes a `mongodump` archive (`<name>.gz`) and `db:restore` replaces the database with it. There is no `db:dump`.
- Moving from the old plugins: `ws db:migrate --dry-run` shows what would happen, `ws db:migrate` copies the configs (including the admin tool settings) without recreating containers or moving data, and offers to move the old backups. The old configs are left untouched, so it is safe to run again. When two old plugins have a service with the same name, it asks you to choose a new name for one of them or to skip it. After that the old plugin can be uninstalled.
- Shell completion is available for the instance, provider, admin tool and database parameters.
