# Configuration

Pressbase is configured with environment variables. Every one is optional for local development. Copy `.env.example` to `.env` at the repository root; core reads it in development.

Environment variables win over `config.json`, which the installer writes into the data folder.

## Environment variables

### Database, data and setup

| Variable | Default | What it does |
| --- | --- | --- |
| `DATABASE_URL` | — | PostgreSQL URL, e.g. `postgres://pressbase:pressbase@localhost:5432/pressbase`. Or `pglite:<dir>` for the built-in database. Without it, the installer asks. |
| `PRESSBASE_DATA_DIR` | `./.pressbase`, relative to core (`apps/core/.pressbase` in development); `/data` in Docker | Where Pressbase keeps its files. See [Data folder](#data-folder). |
| `PRESSBASE_SETUP_TOKEN` | — | The installer asks for this code before it installs. Set it on any server reachable from the internet. |

### Ports and addresses

| Variable | Default | What it does |
| --- | --- | --- |
| `PORT` | `4000` (core); `3000` in Docker (the admin) | Core's port in development. In Docker, the port to publish. |
| `CORE_URL` | `http://localhost:4000` | Where the admin and the public site reach core. |
| `WEB_URL` | `http://localhost:3001` | Where the admin forwards public pages, and where core sends cache purges (comma-separate several instances). |
| `ADMIN_URL` | `http://localhost:3000` | Where the public site sends visitors to install. |

### Public page cache

| Variable | Default | What it does |
| --- | --- | --- |
| `PRESSBASE_REVALIDATE_SECRET` | — | Turns on the page cache for anonymous visitors. A random secret of at least 16 characters (e.g. `openssl rand -hex 32`), shared by core and the public site. Without it, nothing is cached. The Docker image generates one if you don't set it. |
| `PRESSBASE_PAGE_CACHE_MB` | `64` | Memory the page cache may use. |

### Uploads and imports

| Variable | Default | What it does |
| --- | --- | --- |
| `PRESSBASE_MAX_UPLOAD_MB` | `64` | Largest file the media library accepts. Plugin and theme `.zip` files are capped at 32 MB. |
| `PRESSBASE_MAX_IMPORT_MB` | `1024` | Largest WordPress export file Tools → Import accepts. |
| `PRESSBASE_IMPORT_ALLOW_PRIVATE_HOSTS` | off | `1` lets the importer download attachments from private network addresses, such as a WordPress site on your own network. |
| `PRESSBASE_WP_DB_URL` | — | The WordPress database URL for `pressbase migrate wordpress`, so the password stays out of shell history. |

### Email

| Variable | Default | What it does |
| --- | --- | --- |
| `PRESSBASE_SMTP_URL` | — | SMTP server as a URL, e.g. `smtps://user:pass@smtp.example.com:465`. Wins over the separate settings. |
| `PRESSBASE_SMTP_HOST`, `PRESSBASE_SMTP_PORT`, `PRESSBASE_SMTP_USER`, `PRESSBASE_SMTP_PASS`, `PRESSBASE_SMTP_SECURE` | port `587` (`465` when secure) | SMTP server as separate settings. `SECURE=true` uses TLS from the start. |
| `PRESSBASE_MAIL_FROM` | site title + `pressbase@<site host>` | Sender, e.g. `"My Site <hello@example.com>"`. |

### AI

| Variable | Default | What it does |
| --- | --- | --- |
| `PRESSBASE_ANTHROPIC_API_KEY` | — | The Anthropic (Claude) API key. Wins over a key saved in Settings → AI. |
| `PRESSBASE_AI_SUPPORT` | on | `0` turns AI off for the whole site, whatever Settings → AI says. |

See [Building a site with AI](Building-a-Site-with-AI).

### Other

| Variable | Default | What it does |
| --- | --- | --- |
| `PRESSBASE_WORKER` | on | `off` stops this core process from running background jobs and cron events, when another process sharing the database runs them. |
| `PRESSBASE_ALLOW_HTTP_APP_PASSWORDS` | off | `1` accepts application passwords over plain HTTP. Only for trusted private networks. |
| `PRESSBASE_UPDATE_CHECK` | on | `off` stops Site Health from asking GitHub for the latest release. |

## Docker

The image sets these defaults:

| Variable | Default in the image | Notes |
| --- | --- | --- |
| `PRESSBASE_DATA_DIR` | `/data` | Mount a volume here. |
| `PORT` | `3000` | The admin's port inside the container, the one to publish. |
| `PRESSBASE_CORE_PORT`, `PRESSBASE_WEB_PORT` | `4000`, `3001` | Internal ports, fixed when the image is built. Leave them alone. |

`docker-compose.yml` sets `DATABASE_URL` for its PostgreSQL service and passes `PRESSBASE_SETUP_TOKEN`, `PRESSBASE_SMTP_URL` and `PRESSBASE_MAIL_FROM` from a `.env` file next to it.

## Ports

| Port | What | When |
| --- | --- | --- |
| 3000 | The admin, which also forwards the site and the API | Always. The only port to publish in Docker. |
| 4000 | Core API | Development; internal in Docker |
| 3001 | Public site | Development; internal in Docker |
| 5432 | PostgreSQL from `pnpm db:up` or `docker compose` | When you use them |

## Data folder

The data folder (`PRESSBASE_DATA_DIR`) holds:

- `config.json`: the database URL the installer saved;
- the built-in database, when you use it;
- `uploads/`: media files;
- `themes/`: uploaded themes;
- `plugins/`: uploaded plugins;
- `outbox/`: email saved when SMTP isn't set up.

## Mail

Without SMTP settings, Pressbase doesn't send email. It saves each message to `<data folder>/outbox/` as an `.eml` file you can open in a mail app, and logs a line saying so. That's enough to finish a password reset locally: open the newest file and follow the link.

For a real site, set `PRESSBASE_SMTP_URL` or the separate `PRESSBASE_SMTP_*` variables. Outbox files contain working reset links, so delete them when you're done.

## Media storage

Uploads are stored on local disk, in `<data folder>/uploads`, in `YYYY/MM` folders by default. They're served at `/wp-content/uploads/…`, as in WordPress.

Only local storage exists today. An S3-compatible storage adapter is on the [roadmap](Roadmap) but isn't built.

## More

- [Getting started: environment variables](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/development/getting-started.md#environment-variables)
- [`.env.example`](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/.env.example)
- [The public site and its cache](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/architecture/public-site.md)
- [Media](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/architecture/media.md)
