# Memcached

> ⚠ **Plugin is deprecated**
>
> It is replaced by the [Database plugin](/docs/plugins/db) (provider `memcached`). It still works, but it gets no new features or fixes. To migrate:
>
> ```shell
> ws plugin:install db
> ws db:migrate --provider memcached
> ws plugin:remove memcached
> ```
>
> The migration copies only the configs: the containers stay where they are and are shared with the new plugin. After it, don't run `ws memcached:destroy`: it removes the container the migrated instance uses. See [Notes](/docs/plugins/db) on the Database plugin page for the details.

## Installation

```shell
ws plugin:install memcached
```

## Commands

```shell
ws memcached:ls
ws memcached:start [name]
ws memcached:stop [name]
ws memcached:create [name]
ws memcached:destroy <name> [--force] [--yes]
```
