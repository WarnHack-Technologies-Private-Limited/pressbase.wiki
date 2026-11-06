# CLI

`pressbase` manages a site from a terminal or a script, as wp-cli does for WordPress. Command names, flags and output follow wp-cli's.

The full reference, with every command and flag, is [docs/development/cli.md](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/development/cli.md).

## Running it

```bash
pnpm pressbase post list                       # from the repository root
docker exec pressbase pressbase user list      # inside the Docker image (PostgreSQL sites)
pnpm pressbase help post create                # help for any command, or add --help
```

It finds the site as the server does: environment variables first (`DATABASE_URL`, `PRESSBASE_DATA_DIR`, and the repository's `.env`), then `config.json` in the data folder. `--data-dir=<path>` points it at another site.

### With the built-in database

Only one process can open the built-in database. While the server runs, the CLI refuses to start:

```
Error: The built-in database is in use by another Pressbase process (the Pressbase server, process 4242). Stop the Pressbase server first, or use PostgreSQL.
```

Stop the server, run the command, then start the server again. With PostgreSQL, the CLI and the server run side by side.

After a command changes settings, plugins or the theme, restart a running server; the CLI reminds you. Content changes need no restart.

## Global flags

| Flag | |
| --- | --- |
| `--format=<format>` | `table`, `json`, `csv`, `yaml`, `ids` or `count` |
| `--fields=<a,b>` / `--field=<a>` | Only these fields / only this field's value |
| `--user=<id\|login\|email>` | Run as this user, with their capabilities. Without it, the command line is trusted, as in wp-cli. |
| `--yes` | Answer yes to confirmations |
| `--quiet` | Hide informational messages |
| `--data-dir=<path>` | The site's data folder |
| `--debug` | Print the stack when something unexpected fails |

Exit code `0` on success, `1` on an error.

## Commands

| Group | Commands |
| --- | --- |
| `core` | `version`, `install` |
| `db` | `check`, `migrate` |
| `option` | `get`, `add`, `update`, `delete`, `list` |
| `user` | `list`, `get`, `create`, `update`, `delete`, `set-role`, `reset-password`, `application-password create\|list\|delete` |
| `post` | `list`, `get`, `create`, `update`, `delete` |
| `term` | `list`, `create`, `delete` |
| `comment` | `list`, `approve`, `spam`, `delete` |
| `plugin` | `list`, `status`, `activate`, `deactivate`, `install`, `delete` |
| `theme` | `list`, `activate`, `install`, `delete` |
| `cache` | `flush` |
| `rewrite` | `structure` |
| `cron` | `event list\|run\|delete`, `schedule list`, `test` |
| `media` | `regenerate` |
| `ability` | `list`, `get`, `run`, `category list` |
| `ai` | `test` |
| `search-replace` | Replace text across posts, meta, options and comments, keeping JSON valid |
| `import`, `export` | WordPress export files (WXR) |
| `migrate wordpress` | Move a site straight from its WordPress database |

Active plugins can add their own commands, listed in `pressbase help`. Pressbase SEO adds `pressbase pressbase-seo audit`.

wp-cli's `db export`, `db import` and `db query` aren't provided: use `pg_dump` and `psql`.

## Examples

```bash
# Install without the browser
pnpm pressbase core install --builtin-database --url=http://localhost:3000 --title="Field notes" \
  --admin_user=admin --admin_email=admin@example.com

# Create a page from a file, and publish a post
pnpm pressbase post create ./about.html --post_type=page --post_title=About
pnpm pressbase post create ./launch.html --post_title="Launch notes" --post_status=publish --porcelain

# Change a setting
pnpm pressbase option update posts_per_page 5

# An application password for an API client
pnpm pressbase user application-password create admin "My app"

# Move to a new address
pnpm pressbase search-replace http://old.example https://new.example --dry-run

# Run the quality checks on a page
pnpm pressbase ability run core/check-page --input='{"id":12}'
```

Imports and migrations are covered in [Moving from WordPress](Moving-from-WordPress).

## Notes

- Site-building abilities (such as `core/create-page`) write into a user's draft, so they need `--user`.
- `cron test` fails when scheduled events are more than ten minutes late, which means no job worker is running.
- Commands that delete or change a lot ask first. Without a terminal they stop and ask for `--yes`.

## More

- [The pressbase CLI](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/development/cli.md)
- [ADR 0014: the pressbase CLI](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/adr/0014-pressbase-cli.md)
