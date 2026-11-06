# Moving from WordPress

There are two ways to move a WordPress site to Pressbase:

| | WordPress export file (WXR) | Straight from the database |
| --- | --- | --- |
| How | Tools → Import, or `pressbase import` | `pressbase migrate wordpress` (CLI only) |
| You need | An export file from the old site | Read access to its MySQL or MariaDB database |
| Users | Created with a random password (they reset it) | Brought over **with their existing passwords** and roles |
| Settings and SEO data | No | Yes |
| Post types | Those in the file | Every post type |

Both can be run again safely: what's already there is skipped.

## Option 1: a WordPress export file

### In the admin

1. On the WordPress site, go to **Tools → Export**, choose **All content** and download the file.
2. In Pressbase, go to **Tools → Import** and upload the `.xml` file.
3. Check what's in it. Choose who each author's posts belong to: an existing user, or a new user.
4. Leave **Download and import file attachments** on to copy images and files into the media library. The old site must still be online.
5. **Start import.** It runs in the background; you can leave the page. When it's done, a summary lists what was imported, what was skipped and anything that failed, with the reason.

The file can be up to 1024 MB by default (`PRESSBASE_MAX_IMPORT_MB`).

### From the terminal

```bash
pnpm pressbase import site.xml --user=admin
pnpm pressbase import site.xml --user=admin --authors=current --skip=attachment
```

| Option | |
| --- | --- |
| `--user` | Required. The user to import as; needs the `import` capability. |
| `--authors=create\|current` | Create users for the file's authors (default), or give everything to `--user`. |
| `--skip=attachment` | Don't download files. |

The CLI runs the import in its own process, which helps with very large files.

### What comes over

Posts, pages and other registered post types, comments (threaded), categories, tags and other terms, post meta, featured images, menus and media. Classic menus become block menus. Links to old files and pages are pointed at the new ones.

Posts of a type this site doesn't have are skipped and counted ("This site has no "product" post type").

## Option 2: straight from the WordPress database

`pressbase migrate wordpress` reads the site directly from its MySQL or MariaDB database. It brings over what an export file leaves out: users with their passwords and roles, every post type, settings and SEO data. There's no admin screen for this, on purpose: typing database credentials into a web form is a security decision for later.

```bash
# Count what would be migrated; change nothing
pnpm pressbase migrate wordpress --db-url=mysql://reader:secret@localhost/wordpress --dry-run --user=admin

# Migrate, reading files from a local copy of wp-content/uploads
pnpm pressbase migrate wordpress --db-url=mysql://reader:secret@localhost/wordpress \
  --uploads=/srv/old-site/wp-content/uploads --user=admin
```

| Option | What it does |
| --- | --- |
| `--db-url=<url>` | `mysql://user:password@host:3306/database`. Add `?ssl-mode=VERIFY_IDENTITY`, `VERIFY_CA` or `REQUIRED` for TLS (and `ssl-ca=<file>`). Default: the `PRESSBASE_WP_DB_URL` environment variable, which keeps the password out of shell history. |
| `--prefix=<prefix>` | The table prefix (`$table_prefix` in `wp-config.php`). Default `wp_`. |
| `--uploads=<path>` | A copy of the old `wp-content/uploads`. Files are read from it instead of downloaded. Recommended. |
| `--uploads-url=<url>` | Where the old site served uploads from, if not `<siteurl>/wp-content/uploads` (a CDN, say). |
| `--skip=<list>` | Comma-separated: `attachment` (no files), `comments`, `options` (keep this site's settings), or any post type. |
| `--dry-run` | Count users, terms, posts per type and comments. Change nothing. |
| `--user` | Required. Needs `import`, plus `create_users`, `upload_files` and `promote_users` to bring users, files and roles. |

**It only reads.** Every query is a `SELECT` in a read-only transaction, so a MySQL user with only `SELECT` rights is enough, and recommended. The password is never printed. The exit code is 1 if anything failed.

### What carries over

| From WordPress | In Pressbase |
| --- | --- |
| Users | Usernames, emails, display names, profiles and roles. **Their passwords still work**; they're re-hashed on first login. A user who already exists (same username or email) is matched, not duplicated. |
| Posts | Every post type, with meta and terms. Revisions and auto-drafts are left out. Sticky posts stay sticky. |
| Terms | Every registered taxonomy, with parents and meta. Classic menus become block menus. |
| Comments | Threaded, linked to their authors' accounts. Spam is left out. |
| Media | Files, featured images, galleries, alt text and captions. Image sizes are regenerated. |
| SEO | Yoast SEO and Rank Math post and term meta, kept as they were. Pressbase SEO reads Yoast's fields. |
| Settings | Site title and tagline, time zone, language (if installed), date and time formats, reading, discussion and media settings, permalinks, the front page and posts page. |

## What doesn't carry over

- **PHP plugins and classic PHP themes.** Pressbase doesn't run PHP. Block themes work: upload them in Appearance (see [Themes](Themes)).
- The site address (`siteurl`, `home`): the new site keeps its own.
- The admin email, plugins, themes, widgets, role definitions, cron and transients.
- Other user meta (sessions, screen options, plugin data) and plugin tables other than meta.
- Multisite networks: refused.
- Links (`wp_links`), theme mods and menu locations. Choose the header menu in Appearance → Menus.
- Non-Latin slugs are re-made from the title.

## After moving

- **Tools → Site Health** checks the site's security and performance, as in WordPress.
- If links still point at the old address, `pressbase search-replace` fixes them and keeps stored JSON valid:

  ```bash
  pnpm pressbase search-replace http://old.example https://new.example --dry-run
  ```

- To move content back to WordPress, **Tools → Export** writes a file WordPress's importer reads.

## More

- [Import and export](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/architecture/import-export.md)
- [CLI: migrate wordpress](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/development/cli.md#migrate-wordpress)
- [ADR 0016: migrating from a WordPress database](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/adr/0016-wordpress-database-migration.md)
- [WordPress → Pressbase map](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/architecture/wordpress-mapping.md)
