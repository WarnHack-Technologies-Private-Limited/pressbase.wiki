# Troubleshooting

## Starting Pressbase

**`Unable to find package manager binary` from Turborepo.**
Run `corepack enable`, so `pnpm` is on your `PATH`.

**"Something went wrong" in the admin.**
Core isn't running, or isn't reachable at `CORE_URL`. Check the `@pressbase/core:dev` lines in the `pnpm dev` output.

**"The site can't be reached right now" on the public site.**
Core isn't reachable at `CORE_URL`.

**A port is already in use.**
Set `PORT` for core, and `CORE_URL` to match. For the admin or the public site, run `next dev --port` and set `WEB_URL` or `ADMIN_URL` to match.

## Installing

**The installer asks for a setup code.**
`PRESSBASE_SETUP_TOKEN` is set. Enter its value. In Docker, it's in the `.env` file next to `docker-compose.yml`.

**The database connection fails.**
The installer explains what happened and what to try, for example that the server refused the connection and PostgreSQL may not be running.

**The installer offers *Log in* instead of installing.**
The database already holds a Pressbase site. Pressbase won't overwrite it. To start again, see [Installation: Start again](Installation#start-again).

## The public site

**An edit doesn't show on the public site.**
Look at the `x-pressbase-cache` response header. Then check core's log:

- `[cache] … refused the purge`: `PRESSBASE_REVALIDATE_SECRET` differs between core and the public site.
- `[cache] Couldn't reach …`: core's `WEB_URL` doesn't point at the public site.

Logged-in visitors always bypass the cache. `pressbase cache flush` empties it.

**Theme files changed but the site didn't.**
The active theme is cached. Restart core.

## The CLI

**`The built-in database is in use by another Pressbase process`.**
Only one process can open the built-in database. Stop the server, run the command, and start the server again. In Docker, stop the container and use `docker run --rm -v pressbase:/data pressbase pressbase …`. Or use PostgreSQL.

**A setting changed with the CLI doesn't show.**
A running server keeps settings, plugins and the theme in memory. Restart it. Content changes need no restart.

**A command stops and asks for `--yes`.**
Commands that confirm can't ask without a terminal. Add `--yes`.

## Email

**Password reset or welcome emails don't arrive.**
Without SMTP settings, Pressbase saves email to `<data folder>/outbox/` instead of sending it (`apps/core/.pressbase/outbox/` in development). Open the newest `.eml` file. For a real site, set `PRESSBASE_SMTP_URL`. See [Configuration](Configuration#mail).

## Themes and plugins

**A theme upload is refused as not a block theme.**
Pressbase runs block themes only. The theme needs `templates/index.html`.

**A theme or plugin upload is refused because the folder exists.**
For a theme, the admin offers to replace it. For a plugin, delete the installed one first; in-place updates aren't built yet.

**A plugin won't activate.**
The error is shown on the Plugins screen. The plugin stays inactive and the rest of the site keeps working.

**A plugin change doesn't take effect after a rebuild.**
Deactivate and activate the plugin again. With several core processes, restart the others.

## AI

**AI features say AI is off.**
An administrator turns AI on and saves a key in **Settings → AI**. `PRESSBASE_AI_SUPPORT=0` turns AI off whatever the settings say.

**"Daily limit reached".**
The site used its AI requests for the day (UTC). An administrator can raise the limit in Settings → AI. A site build that hits the limit keeps the pages it finished.

**Check the connection** with *Test connection* in Settings → AI, or `pressbase ai test`.

## API clients

**Application passwords are refused.**
They work only over HTTPS or from a local host (`localhost`, `*.localhost`, `*.test`). On a trusted private network, set `PRESSBASE_ALLOW_HTTP_APP_PASSWORDS=1`. They never work on the login form.

## Importing

**Attachments from a site on my own network don't download.**
Private network addresses are blocked by default. Set `PRESSBASE_IMPORT_ALLOW_PRIVATE_HOSTS=1`.

**The import file is too large.**
The default limit is 1024 MB (`PRESSBASE_MAX_IMPORT_MB`). For very large files, use `pressbase import` instead.

## Browser tests (contributors)

**`pnpm e2e` stops with a message about the build.**
The admin and public site bake `CORE_URL` and `WEB_URL` in at build time. To use other ports, build with matching values. See [Testing](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/development/testing.md#running-them).

**`pnpm e2e` won't reuse my running dev servers.**
That's on purpose. Stop `pnpm dev` first, or use other ports.

## Still stuck?

[Open an issue](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/issues/new) with what you did, what you expected and what happened.
