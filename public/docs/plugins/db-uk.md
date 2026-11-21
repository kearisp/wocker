# Плагін Database

> ℹ️ Скоро. Плагін `db` ще не випущений, тому `ws plugin:install db` не працюватиме, доки його не опублікують. Ця сторінка описує, що він буде вміти.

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

Один плагін для всіх контейнерів баз даних вашого workspace. Він має замінити окремі плагіни `mariadb`, `pgsql`, `mongodb`, `redis`, `memcached` та `elastic`. Кожен тип бази даних — це **провайдер**; **інстанс** — один контейнер (або один зовнішній сервер) певного провайдера.

| Провайдер   | База даних    | Адмін-інструмент |
|-------------|---------------|------------------|
| `mariadb`   | MariaDB       | phpMyAdmin       |
| `mysql`     | MySQL         | phpMyAdmin       |
| `pgsql`     | PostgreSQL    | pgAdmin          |
| `redis`     | Redis         | Redis Commander  |
| `elastic`   | Elasticsearch | Kibana           |
| `memcached` | Memcached     | немає            |
| `mongodb`   | MongoDB       | mongo-express    |

## Інсталяція

```shell
ws plugin:install db
```

## Швидкий старт

```shell
# 1) Створіть інстанс (усе, чого бракує — користувача, пароль, сховище — команда запитає)
ws db:create shop --provider mariadb

# 2) Зробіть його інстансом за замовчуванням для свого провайдера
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

# Список інстансів, встановлення або показ значень за замовчуванням
ws db:ls
ws db:use [instance]

# Відкрити клієнт бази даних (mysql, psql, redis-cli, mongosh)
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
  - `-p, --provider <provider>` — провайдер бази даних. Імена інстансів унікальні в межах провайдера, а не між провайдерами, тому вказуйте її, коли два провайдери мають інстанс з однаковим іменем.

- db:create
  - `-p, --provider <provider>` — один із `mariadb`, `mysql`, `pgsql`, `redis`, `elastic`, `memcached`, `mongodb`
  - `-u, --username <user>` — користувач бази даних
  - `--password <password>` — пароль бази даних
  - `--root-password <password>` — root-пароль, для провайдерів, які його мають
  - `-h, --host <host>` — зовнішній хост. Якщо вказано `--host`, інстанс вважається зовнішнім: Docker-контейнер не створюється, але інстанс усе одно показується в адмін-інструменті свого провайдера.
  - `--port <port>` — порт зовнішнього хоста, для провайдерів, яким він потрібен (PostgreSQL)
  - `-s, --storage <storage>` — `filesystem` (тека в каталозі даних) або `volume` (Docker-том)
  - `-i, --image <image>` — Docker-образ, з яким запускається інстанс (наприклад, `postgres:17`)
  - `-v, --volume <volume>` — ім'я Docker-тому
  - `--container-port <port>` — порт, який контейнер відкриває на хості

- db:upgrade
  - `-s, --storage <storage>` — тип сховища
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
  - `-p, --provider <provider>` — мігрувати лише старий плагін цього провайдера
  - `--dry-run` — показати, що буде мігровано, нічого не записуючи
  - `--move-backups` — перенести бекапи старих плагінів без запитання

## Нотатки

- Якщо аргумент `instance` не вказано, команди використовують інстанс за замовчуванням для провайдера. Значення за замовчуванням зберігається окремо для кожного провайдера і встановлюється командою `ws db:use <instance>`; `ws db:use` без аргументів показує поточні значення. Якщо інстанс за замовчуванням є одразу в кількох провайдерів, вкажіть ім'я інстансу або `--provider`.
- Інстанс за замовчуванням не можна видалити без `--force`.
- `ws db:start` без жодного інстансу спочатку створює його.
- Зовнішній інстанс (`--host`) не має контейнера: `db:start` відмовляється його запускати, а `db:destroy` лише прибирає його зі списку. Інструменти PostgreSQL (`db:backup`, `db:restore`, ...) працюють для нього у тимчасовому контейнері.
- Бекапи записуються в `<data dir>/plugins/db/backups/<instance>/<database>/<file>` — така сама структура, яку використовували старі плагіни. Два провайдери з інстансами з однаковим іменем ділять одну теку, тому давайте таким інстансам різні імена, якщо зберігаєте бекапи обох.
- Адмін-інструменти — окремі сервіси. phpMyAdmin, pgAdmin та Redis Commander працюють як один контейнер і показують запущені та зовнішні інстанси **кожного** провайдера, який їх використовує, тож інстанси MariaDB і MySQL ділять один phpMyAdmin. Інструмент перебудовується щоразу, коли такий інстанс запускається, зупиняється, видаляється або (лише зовнішній) створюється.
- Kibana та mongo-express підключені лише до одного сервера, тому запускають контейнер для кожного інстансу. Використовуйте `{name}` у hostname, щоб їх розрізнити, і беріть такий hostname в лапки в shell: `ws db:admin kibana --enable --hostname 'logs-{name}.workspace'`.
- Hostname за замовчуванням: `phpmyadmin.workspace`, `dbadmin-pgsql.workspace`, `redis-commander.workspace`, `kibana-{name}.workspace`, `mongo-express-{name}.workspace`.
- Без опцій `ws db:admin` по черзі питає налаштування інструменту, а без імені інструменту питає, який саме налаштувати (у терміналі).
- Особливості провайдерів:
  - **MySQL / MariaDB** — `db:upgrade --password` відхиляється: користувач уже існує в базі даних, тож зміна налаштування лише завадила б інстансу підключитися.
  - **PostgreSQL** — `db:upgrade` може змінити образ і відкритий порт, але не сховище.
  - **Redis** — пароль необов'язковий. У Redis немає команд dump і backup. `ws db cache --database 2` відкриває `redis-cli` на базі номер 2.
  - **Elasticsearch** — дані завжди зберігаються в Docker-томі. З `--password` логін — `elastic`. Клієнта, dump і backup немає; адмін-інструмент — Kibana.
  - **Memcached** — усе зберігається в пам'яті, тому немає облікових даних, сховища, клієнта, dump, backup та адмін-інструменту.
  - **MongoDB** — для локального інстансу користувач і пароль обов'язкові. `db:backup` записує архів `mongodump` (`<name>.gz`), а `db:restore` замінює ним базу даних. Команди `db:dump` немає.
- Перехід зі старих плагінів: `ws db:migrate --dry-run` показує, що станеться, `ws db:migrate` копіює конфіги (разом із налаштуваннями адмін-інструментів), не перестворюючи контейнери й не переносячи дані, і пропонує перенести старі бекапи. Старі конфіги лишаються недоторканими, тож команду безпечно запускати повторно. Якщо два старі плагіни мають сервіс з однаковим іменем, команда пропонує обрати нове ім'я для одного з них або пропустити його. Після цього старий плагін можна видалити.
- Автодоповнення працює для параметрів інстансу, провайдера, адмін-інструменту та бази даних.
