# Memcached

> ⚠ **Плагін застарів**
>
> Його замінює [плагін Database](/docs/plugins/db) (провайдер `memcached`). Він і далі працює, але нових можливостей і виправлень у ньому не буде. Щоб перейти:
>
> ```shell
> ws plugin:install db
> ws db:migrate --provider memcached
> ws plugin:remove memcached
> ```
>
> Міграція копіює лише конфіги: контейнери лишаються на місці й спільні з новим плагіном. Після неї не запускайте `ws memcached:destroy`: ця команда видаляє контейнер, якими користується мігрований інстанс. Подробиці — у [примітках](/docs/plugins/db) на сторінці плагіна Database.

## Інсталяція

```shell
ws plugin:install memcached
```

## Команди

```shell
ws memcached:ls
ws memcached:start [name]
ws memcached:stop [name]
ws memcached:create [name]
ws memcached:destroy <name> [--force] [--yes]
```
