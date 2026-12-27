# Плагін Database

## Команди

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

Один плагін для всіх контейнерів баз даних вашого workspace. Він замінює окремі плагіни `mariadb`, `pgsql`, `mongodb`, `redis`, `memcached` та `elastic`. Кожен тип бази даних — це **провайдер**; **інстанс** — один контейнер (або один зовнішній сервер) певного провайдера.

| Провайдер   | База даних    | Адмін-інструмент | Образ за замовчуванням                                 |
|-------------|---------------|------------------|--------------------------------------------------------|
| `mariadb`   | MariaDB       | phpMyAdmin       | `mariadb:11.8`                                         |
| `mysql`     | MySQL         | phpMyAdmin       | `mysql:8.4`                                            |
| `pgsql`     | PostgreSQL    | pgAdmin          | `postgres:18-alpine`                                   |
| `redis`     | Redis         | Redis Commander  | `redis:8.6`                                            |
| `elastic`   | Elasticsearch | Kibana           | `docker.elastic.co/elasticsearch/elasticsearch:8.15.3` |
| `memcached` | Memcached     | немає            | `memcached:1.6-alpine`                                 |
| `mongodb`   | MongoDB       | mongo-express    | `mongo:8.0`                                            |

## Інсталяція

```shell
ws plugin:install db
```

## Швидкий старт

```shell
# 1) Створіть інстанс (усе, чого бракує — користувача, пароль, сховище — команда запитає)
ws db:create shop --provider mariadb

# 2) Зробіть його інстансом за замовчуванням (перший створений інстанс уже ним є)
ws db:use shop

# 3) Запустіть
ws db:start

# 4) Підключіться клієнтом бази даних
ws db

# 5) Зробіть бекап і відновіть його пізніше
ws db:backup --database shop
ws db:restore --database shop
```

## Команди

```shell
# Створення, зміна та видалення інстансів
ws db:create [instance] [-p <provider>]
ws db:upgrade [instance] [-i <image>] [--container-port <port>]
ws db:destroy <instance> [-f|--force] [-y|--yes]

# Життєвий цикл
ws db:start [instance] [-r|--restart]
ws db:stop [instance]

# Список інстансів, встановлення або показ інстансу за замовчуванням
ws db:ls
ws db:use [instance]

# Відкрити клієнт бази даних (mariadb, mysql, psql, redis-cli, mongosh)
ws db [instance] [-d <database>]

# Дампи, бекапи та відновлення
ws db:dump [instance] [-d <database>]
ws db:backup [instance] [-d <database>] [-f <filename>] [-D|--delete]
ws db:restore [instance] [-d <database>] [-f <filename>]

# Адмін-інструменти (phpMyAdmin, pgAdmin, Redis Commander, Kibana, mongo-express)
ws db:admin [tool] [--enable | --disable] [--hostname <hostname>]

# Перехід зі старих плагінів окремих баз даних
ws db:migrate [--dry-run] [--move-backups]
```

## Опис опцій

- Спільна для всіх команд, що приймають інстанс
  - `-p, --provider <provider>` — провайдер бази даних. З іменем інстансу лише перевіряє, що інстанс належить цьому провайдеру. Без імені обирає інстанс цього провайдера: інстанс за замовчуванням, якщо він цього провайдера, інакше єдиний, інакше пропонує вибрати (у терміналі).

- db:create
  - `-p, --provider <provider>` — один із `mariadb`, `mysql`, `pgsql`, `redis`, `elastic`, `memcached`, `mongodb`
  - `-u, --username <user>` — користувач бази даних
  - `--password <password>` — пароль бази даних
  - `--root-password <password>` — root-пароль, для провайдерів, які його мають
  - `-h, --host <host>` — зовнішній хост. Якщо вказано `--host`, інстанс вважається зовнішнім: Docker-контейнер не створюється, але інстанс усе одно показується в адмін-інструменті свого провайдера.
  - `--port <port>` — порт зовнішнього хоста, для провайдерів, яким він потрібен
  - `-s, --storage <storage>` — `filesystem` (тека в каталозі даних) або `volume` (Docker-том)
  - `-i, --image <image>` — Docker-образ, з яким запускається інстанс (наприклад, `postgres:17`)
  - `-v, --volume <volume>` — ім'я Docker-тому
  - `--container-port <port>` — порт, який контейнер відкриває на хості

- db:upgrade
  - `-s, --storage <storage>` — тип сховища. Його зміна скидає `--volume`, заданий для старого сховища, а дані не переносяться.
  - `-v, --volume <volume>` — ім'я тому
  - `-i, --image <image>` — Docker-образ
  - `--container-port <port>` — порт, який контейнер відкриває на хості
  - `--password <password>` — новий пароль, лише там, де це налаштування контейнера (Redis та Elasticsearch). Щоб застосувати його, перезапустіть інстанс командою `ws db:start --restart`.

- db:destroy
  - `-f, --force` — видалити також інстанс за замовчуванням
  - `-y, --yes` — не питати підтвердження

- db:start
  - `-r, --restart` — перезапустити інстанс, якщо він уже запущений

- db:ls
  - `-p, --provider <provider>` — показати лише інстанси цього провайдера

- db / db:dump
  - `-d, --database <name>` — база даних, до якої підключитися або яку вивантажити

- db:backup
  - `-d, --database <name>` — база даних для бекапу
  - `-f, --filename <name>` — ім'я файлу бекапу
  - `-D, --delete` — видалити вказаний файл бекапу замість створення нового
  - `-y, --yes` — не питати підтвердження при видаленні

- db:restore
  - `-d, --database <name>` — база даних для відновлення
  - `-f, --filename <name>` — файл бекапу для відновлення

- db:admin
  - `[tool]` — `phpmyadmin`, `pgadmin`, `redis-commander`, `kibana` або `mongo-express`
  - `--enable` / `--disable` — увімкнути або вимкнути інструмент
  - `--hostname <hostname>` — hostname інструменту. Kibana та mongo-express запускають окремий контейнер для кожного інстансу, а `{name}` у hostname замінюється на ім'я інстансу.
  - `--login <login>` — логін інструменту, для інструментів, які його мають (pgAdmin)
  - `--password <password>` — пароль інструменту, для інструментів, які його мають (pgAdmin)
  - `--skip-password` — не питати паролі серверів в інструменті (pgAdmin)

- db:migrate
  - `-p, --provider <provider>` — мігрувати лише старий плагін цього провайдера (`mysql` і `elastic` його не мають, тому відхиляються)
  - `--dry-run` — показати, що буде мігровано, нічого не записуючи
  - `--move-backups` — перенести бекапи старих плагінів без запитання. Без терміналу й без цього прапорця бекапи лишаються на місці.

## Нотатки

- Імена інстансів унікальні серед усіх провайдерів: `db:create` відхиляє ім'я, яке вже має інстанс будь-якого провайдера.
- Інстанс за замовчуванням один на всі провайдери: це перший створений інстанс, доки `ws db:use <instance>` не зробить таким інший. `ws db:use` без аргументів показує його. Якщо аргумент `instance` не вказано, команди використовують інстанс за замовчуванням.
- Інстанс за замовчуванням не можна видалити без `--force`.
- `ws db:start` спочатку створює інстанс, якщо їх немає (серед інстансів провайдера, вказаного через `--provider`).
- Образ інстансу завжди записується в його конфіг, тож нова версія плагіна з іншим образом за замовчуванням не змінює образ наявного інстансу; це робить `db:upgrade --image`.
- Зовнішній інстанс (`--host`) не має контейнера: `db:start` відмовляється його запускати, а `db:destroy` лише прибирає його зі списку. Інструменти PostgreSQL (`db:backup`, `db:restore`, ...) працюють для нього у тимчасовому контейнері.
- Бекапи записуються в `<data dir>/plugins/db/backups/<instance>/<database>/<file>` — така сама структура, яку використовували старі плагіни.
- Адмін-інструменти — окремі сервіси. phpMyAdmin, pgAdmin та Redis Commander працюють як один контейнер і показують запущені та зовнішні інстанси **кожного** провайдера, який їх використовує, тож інстанси MariaDB і MySQL ділять один phpMyAdmin. Інструмент перебудовується щоразу, коли такий інстанс запускається, зупиняється, видаляється або (лише зовнішній) створюється.
- Kibana та mongo-express підключені лише до одного сервера, тому запускають контейнер для кожного інстансу. Використовуйте `{name}` у hostname, щоб їх розрізнити, і беріть такий hostname в лапки в shell: `ws db:admin kibana --enable --hostname 'logs-{name}.workspace'`.
- Hostname за замовчуванням: `phpmyadmin.workspace`, `dbadmin-pgsql.workspace`, `redis-commander.workspace`, `kibana-{name}.workspace`, `mongo-express-{name}.workspace`.
- Без опцій `ws db:admin` по черзі питає налаштування інструменту, а без імені інструменту питає, який саме налаштувати (у терміналі).
- Особливості провайдерів:
  - **MySQL / MariaDB** — `db:upgrade --password` відхиляється: користувач уже існує в базі даних, тож зміна налаштування лише завадила б інстансу підключитися.
  - **PostgreSQL** — `db:upgrade` може змінити образ і відкритий порт, але не сховище. Postgres 18 і новіші тримають дані в `/var/lib/postgresql`, старші — у `/var/lib/postgresql/data`; плагін визначає це за тегом образу.
  - **Redis** — пароль необов'язковий. У Redis немає команд dump і backup. `ws db cache --database 2` відкриває `redis-cli` на базі номер 2. Дані у файловому сховищі зберігаються в `<data dir>/db/redis/<name>`. Якщо вони ще лежать у `<data dir>/plugins/redis/<name>`, де їх тримали старий плагін і версія 1.0.0 цього, `ws db:start` зупиняє інстанс (навіть без `--restart`), переносить дані й запускає його знову. Якщо дані є в обох каталогах, команда завершується помилкою і нічого не перезаписує.
  - **Elasticsearch** — дані завжди зберігаються в Docker-томі. З `--password` логін — `elastic`. Клієнта, dump і backup немає; адмін-інструмент — Kibana. Старий плагін `elastic` не мігрується.
  - **Memcached** — усе зберігається в пам'яті, тому немає облікових даних, сховища, клієнта, dump, backup та адмін-інструменту.
  - **MongoDB** — дані лежать у двох томах (`wocker-mongodb-<name>` і `wocker-mongodb-config-<name>`). Для локального інстансу користувач і пароль обов'язкові, а `db:upgrade --password` відхиляється. `db:backup` записує архів `mongodump` (`<name>.gz`), а `db:restore` замінює ним базу даних. Команди `db:dump` немає.
- Перехід зі старих плагінів (`mariadb`, `pgsql`, `redis`, `memcached`, `mongodb`): `ws db:migrate --dry-run` показує, що станеться, `ws db:migrate` копіює конфіги (разом із налаштуваннями адмін-інструментів), не перестворюючи контейнери й не переносячи дані, і питає, чи перенести старі бекапи в новий каталог (`db:restore` шукає лише там). Контейнери зберігають свої імена (`<provider>-<name>.ws`), дані лишаються в `<data dir>/db/<provider>/<name>` або у своєму томі, а інстанс без образу отримує образ за замовчуванням свого старого плагіна. Старі конфіги лишаються недоторканими, тож команду безпечно запускати повторно.
- Кожен старий плагін мав власний інстанс за замовчуванням. Інстансом за замовчуванням стає той, що був у першого мігрованого плагіна, якщо такого ще немає; решту названо у звіті.
- Якщо старий інстанс має ім'я, яке вже має інстанс іншого провайдера, `db:migrate` пропонує обрати для нього нове ім'я (пропонується `<provider>-<name>`) або пропустити його. Перейменований інстанс зберігає свій контейнер і дані: їхні старі імена записуються в його конфіг як `containerName` і `volume`. Такий том вважається користувацьким, тож `db:destroy` його не видаляє; видаліть його командою `docker volume rm`.

> ⚠ Після міграції інстанс і сервіс старого плагіна — це один і той самий контейнер з тими самими даними. Не прибирайте старий конфіг командами старого плагіна: `ws mariadb:destroy <name>` (а також `pgsql:destroy`, `redis:destroy`, `mongodb:destroy`, ...) видаляє дані, якими користується мігрований інстанс. Натомість видаліть старий плагін командою `ws plugin:remove <plugin>`, яка залишає дані на місці, і не видаляйте вручну `<data dir>/plugins/redis/`, доки не запустите кожен Redis-інстанс із файловим сховищем через `ws db:start`: там лежать ще не перенесені дані.

- Автодоповнення працює для параметрів інстансу, провайдера, адмін-інструменту та бази даних.
