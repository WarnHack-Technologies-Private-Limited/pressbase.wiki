# Upgrading and backups

Pressbase is a developer preview, and the docs don't describe a full upgrade or backup procedure yet. This page collects what they do say.

## Upgrading

- **Database migrations run when the server starts.** You don't need a separate step.
- To check or run them by hand, use the [CLI](CLI):

  ```bash
  pnpm pressbase db check     # applied and pending migrations; exits 1 if any are pending
  pnpm pressbase db migrate   # apply pending migrations
  ```

- **Site Health tells you about new releases.** Tools → Site Health asks GitHub for the latest release and recommends upgrading when it's newer. `PRESSBASE_UPDATE_CHECK=off` turns that check off.
- With Docker, `docker compose up --build` rebuilds the image from your checkout.

## What to back up

A Pressbase site is two things: its database and its data folder.

| Part | What's in it | How |
| --- | --- | --- |
| PostgreSQL database | Content, users, settings, comments, menus, styles | PostgreSQL's own tools: `pg_dump` and `psql`. The CLI doesn't wrap them. |
| Data folder (`PRESSBASE_DATA_DIR`; `/data` in Docker) | `config.json`, uploads, uploaded themes and plugins, the mail outbox, and the built-in database if you use it | Copy the folder or the Docker volume. |

The built-in database belongs to one process at a time. It isn't meant for live sites.

## Exporting content

Tools → Export, or `pressbase export`, writes a WordPress export file (WXR). WordPress's importer reads it too.

```bash
pnpm pressbase export --dir=backups
```

An export file holds every post type (posts, pages, attachments, menus, synced patterns), every category, tag and term, comments (not spam), and the authors of the exported posts. Media files are referenced by address, not included. It doesn't hold users' passwords or the site's settings, so it isn't a full backup.

## Coming later

A first-party **Backups** plugin is on the [roadmap](Roadmap) with Forms, Anti-spam, Analytics and Security. Its order isn't decided yet.
