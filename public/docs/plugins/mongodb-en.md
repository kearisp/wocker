# MongoDB

> ⚠ **Plugin is deprecated**
>
> It is replaced by the [Database plugin](/docs/plugins/db) (provider `mongodb`). It still works, but it gets no new features or fixes. To migrate:
>
> ```shell
> ws plugin:install db
> ws db:migrate --provider mongodb
> ws plugin:remove mongodb
> ```
>
> The migration copies only the configs: the containers and the data stay where they are and are shared with the new plugin. After it, don't run `ws mongodb:destroy`: it removes the data the migrated instance uses. See [Notes](/docs/plugins/db) on the Database plugin page for the details.

## Commands

```shell
ws mongodb:create [name]
ws mongodb:destroy <name>
ws mongodb:use <name>
ws mongodb:start [name]
ws mongodb:stop [name]
```


## Installation

```shell
ws plugin:install mongodb
```

```hosts
# /etc/hosts

127.0.0.1 dbadmin-mongodb.workspace
```
