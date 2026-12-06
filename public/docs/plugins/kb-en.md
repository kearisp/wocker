# Knowledge Base Plugin

## Commands

```shell
ws kb:login [account] [-t <type>] [--url <url>] [--login <login>]
ws kb:accounts
ws kb:create [instance] [-p <provider>] [-a <account>]
ws kb:ls [-p <provider>]
ws kb:link [instance] [-n <project>] [--path <dir>]
ws kb:fetch [instance] [page] [-n <project>]
ws kb:pull [instance] [-n <project>] [-c|--clear] [-y|--yes]
```

The plugin downloads Jira issues, Confluence pages and Trello cards, with their attachments, as markdown into the project, so they can be read offline or given to an AI agent as context. An **account** holds the credentials (Atlassian for Jira and Confluence, or Trello). An **instance** is one knowledge base of one **provider**, read with one account. A project links the instances it needs and keeps their files in one directory.

| Provider     | Account type | `kb:pull` downloads                      | `kb:fetch` takes                                    |
|--------------|--------------|------------------------------------------|-----------------------------------------------------|
| `jira`       | `atlassian`  | issues assigned to you that are not done | an issue key (`PROJ-123`) or its URL                |
| `confluence` | `atlassian`  | pages you marked as favourites           | a page id, a page URL or a short link (`/wiki/x/…`) |
| `trello`     | `trello`     | cards you are a member of                | a card URL, its short link or its id                |

## Installation

```shell
ws plugin:install kb
```

## Quick start

```shell
# 1) Add an account (the token is asked for in the terminal)
ws kb:login work --type atlassian --url https://example.atlassian.net --login me@example.com

# 2) Create an instance that reads Jira with this account
ws kb:create tasks --provider jira --account work

# 3) Link it to the current project; the files go to .ai/tasks
ws kb:link tasks --path .ai

# 4) Download your issues
ws kb:pull

# 5) Or download a single issue
ws kb:fetch tasks PROJ-123
```

## Commands

```shell
# Accounts
ws kb:login [account] [-t <type>] [--url <url>] [--login <login>]
ws kb:accounts

# Instances
ws kb:create [instance] [-p <provider>] [-a <account>]
ws kb:ls [-p <provider>]

# Link an instance to the project and set the directory for its files
ws kb:link [instance] [--path <dir>]

# Download one document, or everything from the linked instances
ws kb:fetch [instance] [page]
ws kb:pull [instance] [-c|--clear] [-y|--yes]
```

## Options reference

- Common to `kb:link`, `kb:fetch` and `kb:pull`
  - `-n, --name <project>` — project name; the current project by default

- kb:login
  - `-t, --type <type>` — account type: `atlassian` or `trello`. For an existing account it must match its type.
  - `--url <url>` — site URL of the knowledge base, for Atlassian (e.g. `https://example.atlassian.net`)
  - `--login <login>` — the email for Atlassian, the API key for Trello

- kb:create
  - `-p, --provider <provider>` — one of `jira`, `confluence`, `trello`
  - `-a, --account <account>` — account to read the knowledge base with. An account that does not exist is created first, as with `kb:login`.

- kb:ls
  - `-p, --provider <provider>` — show only the instances of this provider

- kb:link
  - `--path <dir>` — directory for the downloaded files, relative to the project; `.ai` by default. It has to be inside the project.

- kb:pull
  - `-c, --clear` — offer to delete previously pulled documents that are no longer on the list (for example, an issue that is done or assigned to someone else)
  - `-y, --yes` — with `--clear`, delete all of them without asking. Required when there is no terminal.

## Notes

- Every argument that is left out is asked for in the terminal. Without a terminal, `kb:fetch` needs the instance (when several are linked) and the page.
- The token is always asked for in the terminal and is kept in the wocker keystore, not in the config. When an account is updated, an empty answer keeps the current token.
- Atlassian needs the site URL, the email and an [API token](https://id.atlassian.com/manage-profile/security/api-tokens). Trello needs the API key; without a token `kb:login` prints the link that creates one with read access for that key.
- There is one directory for all the instances of a project, and every instance gets a directory of its own in it: `<dir>/<instance>/<document>/<document>.md`, with the attachments in `<dir>/<instance>/<document>/attachments/`.
- With no instance, `kb:fetch` uses the only linked one or asks you to pick one, and `kb:pull` downloads from every linked instance.
- `kb:pull` overwrites documents downloaded before. It writes the downloaded ones to `<dir>/<instance>/.pull.json`, and that list is what `--clear` compares with. When the list of documents could not be read to the end, nothing is deleted.
- Accounts and instances are kept in `<data dir>/plugins/kb/config.json`; the linked instances and the directory are kept in the project config.
- Completion is supported for the instance name: `kb:link` suggests all the instances, `kb:fetch` and `kb:pull` the ones linked to the project.
