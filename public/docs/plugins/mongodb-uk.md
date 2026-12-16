# MongoDB

> ⚠ **Плагін застарів**
>
> Його замінює [плагін Database](/docs/plugins/db) (провайдер `mongodb`). Він і далі працює, але нових можливостей і виправлень у ньому не буде. Щоб перейти:
>
> ```shell
> ws plugin:install db
> ws db:migrate --provider mongodb
> ws plugin:remove mongodb
> ```
>
> Міграція копіює лише конфіги: контейнери і дані лишаються на місці й спільні з новим плагіном. Після неї не запускайте `ws mongodb:destroy`: ця команда видаляє дані, якими користується мігрований інстанс. Подробиці — у [примітках](/docs/plugins/db) на сторінці плагіна Database.

## Команди

```shell
ws mongodb:create [name]
ws mongodb:destroy <name> [--yes] [--force]
ws mongodb:use <name>
ws mongodb:start [name]
ws mongodb:stop [name]
```


## Інсталяція

```shell
ws plugin:install mongodb
```

```hosts
# /etc/hosts

127.0.0.1 dbadmin-mongodb.workspace
```
