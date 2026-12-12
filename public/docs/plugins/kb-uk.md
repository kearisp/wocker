# Плагін Knowledge Base

## Команди

```shell
ws kb:login [account] [-t <type>] [--url <url>] [--login <login>]
ws kb:accounts
ws kb:create [instance] [-p <provider>] [-a <account>]
ws kb:ls [-p <provider>]
ws kb:link [instance] [-n <project>] [--path <dir>]
ws kb:fetch [instance] [page] [-n <project>]
ws kb:pull [instance] [-n <project>] [-c|--clear] [-y|--yes]
```

Плагін завантажує задачі Jira, сторінки Confluence і картки Trello разом із вкладеннями у форматі markdown у проєкт, щоб їх можна було читати офлайн або дати AI-агенту як контекст. **Акаунт** зберігає облікові дані (Atlassian для Jira та Confluence або Trello). **Інстанс** — одна база знань одного **провайдера**, яку читають одним акаунтом. Проєкт прив'язує потрібні йому інстанси й зберігає їхні файли в одній теці.

| Провайдер    | Тип акаунта  | `kb:pull` завантажує                          | `kb:fetch` приймає                                          |
|--------------|--------------|-----------------------------------------------|-------------------------------------------------------------|
| `jira`       | `atlassian`  | незавершені задачі, призначені вам            | ключ задачі (`PROJ-123`) або її URL                         |
| `confluence` | `atlassian`  | сторінки, які ви додали в обране              | id сторінки, URL сторінки або коротке посилання (`/wiki/x/…`) |
| `trello`     | `trello`     | картки, учасником яких ви є                   | URL картки, її коротке посилання або id                     |

## Інсталяція

```shell
ws plugin:install kb
```

## Швидкий старт

```shell
# 1) Додайте акаунт (токен запитується в терміналі)
ws kb:login work --type atlassian --url https://example.atlassian.net --login me@example.com

# 2) Створіть інстанс, який читає Jira цим акаунтом
ws kb:create tasks --provider jira --account work

# 3) Прив'яжіть його до поточного проєкту; файли підуть у .ai/tasks
ws kb:link tasks --path .ai

# 4) Завантажте свої задачі
ws kb:pull

# 5) Або завантажте одну задачу
ws kb:fetch tasks PROJ-123
```

## Команди

```shell
# Акаунти
ws kb:login [account] [-t <type>] [--url <url>] [--login <login>]
ws kb:accounts

# Інстанси
ws kb:create [instance] [-p <provider>] [-a <account>]
ws kb:ls [-p <provider>]

# Прив'язати інстанс до проєкту і задати теку для його файлів
ws kb:link [instance] [--path <dir>]

# Завантажити один документ або все з прив'язаних інстансів
ws kb:fetch [instance] [page]
ws kb:pull [instance] [-c|--clear] [-y|--yes]
```

## Опис опцій

- Спільна для `kb:link`, `kb:fetch` і `kb:pull`
  - `-n, --name <project>` — назва проєкту; за замовчуванням поточний проєкт

- kb:login
  - `-t, --type <type>` — тип акаунта: `atlassian` або `trello`. Для наявного акаунта має збігатися з його типом.
  - `--url <url>` — URL сайту бази знань, для Atlassian (наприклад, `https://example.atlassian.net`)
  - `--login <login>` — email для Atlassian, API-ключ для Trello

- kb:create
  - `-p, --provider <provider>` — один із `jira`, `confluence`, `trello`
  - `-a, --account <account>` — акаунт, яким читати базу знань. Якщо такого акаунта немає, його спершу буде створено, як у `kb:login`.

- kb:ls
  - `-p, --provider <provider>` — показати лише інстанси цього провайдера

- kb:link
  - `--path <dir>` — тека для завантажених файлів відносно проєкту; за замовчуванням `.ai`. Вона має бути всередині проєкту.

- kb:pull
  - `-c, --clear` — запропонувати видалити раніше завантажені документи, яких більше немає в списку (наприклад, задачу, яку завершено або призначено іншій людині)
  - `-y, --yes` — разом із `--clear` видалити їх усі без запитань. Обов'язкова, коли немає термінала.

## Нотатки

- Кожен пропущений аргумент запитується в терміналі. Без термінала `kb:fetch` потребує інстанс (коли прив'язано кілька) і сторінку.
- Токен завжди запитується в терміналі й зберігається в keystore wocker, а не в конфігу. Під час оновлення акаунта порожня відповідь залишає поточний токен.
- Для Atlassian потрібні URL сайту, email і [API-токен](https://id.atlassian.com/manage-profile/security/api-tokens). Для Trello потрібен API-ключ; без токена `kb:login` друкує посилання, яке створює токен із доступом на читання для цього ключа.
- Для всіх інстансів проєкту є одна тека, і кожен інстанс має в ній власну теку: `<dir>/<instance>/<document>/<document>.md`, а вкладення — у `<dir>/<instance>/<document>/attachments/`.
- Без інстансу `kb:fetch` бере єдиний прив'язаний або просить вибрати, а `kb:pull` завантажує з усіх прив'язаних інстансів.
- `kb:pull` перезаписує раніше завантажені документи. Завантажені він записує в `<dir>/<instance>/.pull.json`, і саме з цим списком порівнює `--clear`. Якщо список документів не вдалося прочитати до кінця, нічого не видаляється.
- Акаунти й інстанси зберігаються в `<data dir>/plugins/kb/config.json`; прив'язані інстанси і тека — у конфігу проєкту.
- Підтримується автодоповнення назви інстансу: `kb:link` пропонує всі інстанси, `kb:fetch` і `kb:pull` — прив'язані до проєкту.
