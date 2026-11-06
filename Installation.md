# Installation

You can run Pressbase from a checkout with pnpm, or as one Docker container. Either way, the web installer finishes the setup.

## Requirements

- **Node.js 22.12 or newer.** 24 is recommended (see `.nvmrc`).
- **pnpm.** Run `corepack enable` once. The version pinned in `package.json` is then used automatically.
- **PostgreSQL 14 or newer**, for a real site. It's optional for trying Pressbase: the built-in database needs no server.

With Docker, you only need Docker.

## Quick start with pnpm

```bash
git clone https://github.com/WarnHack-Technologies-Private-Limited/pressbase.git
cd pressbase
corepack enable
pnpm install
pnpm dev
```

Open <http://localhost:3000> and follow the installer. If you have no PostgreSQL server, choose **Built-in database**.

`pnpm dev` starts three apps:

| App | Address |
| --- | --- |
| Admin, and the site through it | <http://localhost:3000> |
| Core API | <http://localhost:4000/wp-json> |
| Public site, directly | <http://localhost:3001> |

After installing, <http://localhost:3000> shows the public site and `/admin` the admin, on the same address, as in WordPress.

## PostgreSQL or the built-in database

| | PostgreSQL | Built-in database (PGlite) |
| --- | --- | --- |
| Use it for | Real sites | Trying Pressbase, and tests |
| Needs | A PostgreSQL 14+ server | Nothing |
| Where the data is | Your server | The data folder (`apps/core/.pressbase` in development, `/data` in Docker) |
| CLI while the server runs | Yes | No: only one process can open it at a time |

The installer labels the built-in database as not meant for live sites, both when you choose it and on the dashboard.

### PostgreSQL from Docker, for development

```bash
pnpm db:up                       # postgres:17 on localhost:5432 (user, password and database: pressbase)
cp .env.example .env
# in .env: DATABASE_URL=postgres://pressbase:pressbase@localhost:5432/pressbase
pnpm dev
```

With `DATABASE_URL` set, the installer skips its database step. Without it, you can type the same details into the installer, which saves them to `config.json` in the data folder.

## The installer

| Step | What happens |
| --- | --- |
| **Welcome** | What you'll need, system checks (Node.js version, a writable data folder), and the setup code if one is required. |
| **Database** | PostgreSQL (details or a URL, optional SSL) or the built-in database. *Connect and continue* tests the connection first. Skipped when `DATABASE_URL` is set. |
| **Your site** | Site title, username, password (a strong one is suggested), email, and whether search engines may index the site. |
| **Done** | A summary. You're already signed in as the administrator. |

The site gets the bundled Pressbase theme, a sample post, a sample page and a sample comment. Your browser's time zone becomes the site's.

If the database already holds a Pressbase site, the installer offers *Log in* instead of overwriting it.

### Protect a public install

Until installation finishes, whoever reaches the installer first can claim the site. On any server reachable from the internet, set `PRESSBASE_SETUP_TOKEN`. The installer then asks for that code.

## Install from the terminal

The [CLI](CLI) can install without a browser:

```bash
pnpm pressbase core install --builtin-database --url=http://localhost:3000 \
  --title="My site" --admin_user=admin --admin_email=you@example.com
```

Use `--database-url=<postgres-url>` instead of `--builtin-database` for PostgreSQL. Without `--admin_password`, a strong password is generated and printed.

## Docker

One image runs core, the admin and the public site. Only port 3000 needs publishing. The site's files live in a volume at `/data`.

The image is built from the repository's `Dockerfile`. Release tags publish it to `ghcr.io/warnhack-technologies-private-limited/pressbase`. You can always build it from your checkout:

```bash
git clone https://github.com/WarnHack-Technologies-Private-Limited/pressbase.git && cd pressbase
docker build -t pressbase .
docker run -d --name pressbase -p 3000:3000 -v pressbase:/data pressbase
```

Open <http://localhost:3000> and follow the installer. Without `DATABASE_URL`, it offers the built-in database (kept in the `/data` volume) or your PostgreSQL server's details.

### Docker with PostgreSQL

For a real site, use `docker-compose.yml`. It runs Pressbase and PostgreSQL 17:

```bash
echo "PRESSBASE_SETUP_TOKEN=$(openssl rand -hex 16)" > .env   # the installer will ask for it
docker compose up -d --build
```

`--build` builds the image from your checkout instead of pulling it. The compose file also publishes PostgreSQL on port 5432 for `pnpm dev` on the host; remove that port on a server.

Environment variables for the image are in [Configuration](Configuration#docker).

### The CLI in Docker

```bash
docker exec pressbase pressbase plugin list
```

This works when the site uses PostgreSQL. The built-in database belongs to the running server, so stop the container first and run the image once:

```bash
docker run --rm -v pressbase:/data pressbase pressbase plugin list
```

## Start again

| Setup | Reset with |
| --- | --- |
| Built-in database | Stop `pnpm dev`, then `rm -rf apps/core/.pressbase` |
| PostgreSQL from `pnpm db:up` | `docker compose down -v && pnpm db:up` |
| PostgreSQL entered in the installer | Drop and recreate the database, then `rm apps/core/.pressbase/config.json` |

## More

- [Getting started](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/development/getting-started.md): the full setup guide, including how the Docker image is built.
- [Installer](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/architecture/installer.md): site states and how the installer works.
- [Troubleshooting](Troubleshooting) if something doesn't start.
