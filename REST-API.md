# REST API and WordPress compatibility

Everything is served under `/wp-json`, as in WordPress:

- **`wp/v2/*`** routes use WordPress's names, fields and behaviour, so existing clients, headless front ends and mobile apps keep working.
- **`pressbase/v1/*`** routes are Pressbase's own.

The full endpoint list is in [docs/architecture/rest-api.md](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/architecture/rest-api.md).

## What's WordPress-compatible

| Area | Routes |
| --- | --- |
| Index | `GET /wp-json` |
| Content | `/wp/v2/posts`, `/wp/v2/pages`, revisions and autosaves, `/wp/v2/types`, `/wp/v2/statuses` |
| Terms | `/wp/v2/categories`, `/wp/v2/tags`, `/wp/v2/taxonomies` |
| People | `/wp/v2/users` (including `me`), application passwords |
| Media | `/wp/v2/media`; files at `/wp-content/uploads/…` |
| Comments | `/wp/v2/comments`, and the classic form at `/wp-comments-post` |
| Search | `/wp/v2/search` |
| Settings | `/wp/v2/settings` |
| Blocks | `/wp/v2/block-types`, `/wp/v2/block-renderer`, `/wp/v2/block-patterns/patterns` and `/categories`, `/wp/v2/blocks` (synced patterns) |
| Themes and styles | `/wp/v2/themes`, `/wp/v2/global-styles` (with revisions and variations), `/wp/v2/templates`, `/wp/v2/template-parts` |
| Menus | `/wp/v2/navigation` |
| Plugins | `/wp/v2/plugins` (Pressbase plugins, installed from a `.zip`) |
| Block editor | `/wp-block-editor/v1/settings`, `/wp-block-editor/v1/navigation-fallback` |
| Site Health | `/wp-site-health/v1/…` |
| Abilities | `/wp-abilities/v1/…` (WordPress 7's Abilities API) |

Collections take WordPress's parameters and send `X-WP-Total` and `X-WP-TotalPages`. Roles and capabilities are WordPress's.

Not provided: XML-RPC, trackbacks and pingbacks. They're [non-goals](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/vision.md#non-goals).

## Pressbase's own namespaces

| Namespace | For |
| --- | --- |
| `pressbase/v1` | The installer, login and password reset, the dashboard, counts for the admin, rendering public pages, theme install and delete, global styles previews, Site Health, Settings → AI, quality checks (`/check-page`), changesets, the site builder, Studio's AI routes and checklist |
| `wp-abilities/v1` | Listing and running abilities |
| A plugin's own namespace | Routes added by active plugins. Each plugin's namespace starts with its name. |

## Authentication

### In the browser

A session cookie from logging in. Every request that changes something also needs the header `X-Pressbase-Request: 1`, which protects against cross-site requests.

### API clients: application passwords

Create one on your **Profile** screen, or with the CLI:

```bash
pnpm pressbase user application-password create admin "My app"
```

It's shown once. Then send it with HTTP Basic authentication:

```bash
curl -u 'admin:abcd EFGH 1234 ijkl MNOP 5678' https://example.com/wp-json/wp/v2/users/me
```

- Application passwords work **only over HTTPS**, or from a local development host (`localhost`, `*.localhost`, `*.test`). `PRESSBASE_ALLOW_HTTP_APP_PASSWORDS=1` lifts this on trusted private networks.
- They never work on the login form.
- Requests with an `Authorization` header don't need the `X-Pressbase-Request` header.
- Each one can be revoked on its own. Failed attempts are throttled.

## Errors

Errors have WordPress's shape:

```json
{
  "code": "rest_invalid_param",
  "message": "Invalid parameter(s): title",
  "data": { "status": 400, "params": { "title": "Give your site a name." } }
}
```

Codes follow WordPress where one exists (`rest_forbidden`, `rest_post_invalid_id`…). Pressbase-only codes start with `pressbase_`.

## Compatibility beyond the API

| WordPress | Pressbase |
| --- | --- |
| Posts, pages, custom post types, taxonomies, meta, options | Same model, on PostgreSQL |
| Roles and capabilities | Same names and rules |
| Actions and filters | Same hook names, for Pressbase plugins |
| Block markup | Stored and rendered as WordPress does |
| Block themes | Run unchanged ([Themes](Themes)) |
| Password hashes | Logins with existing WordPress hashes work |
| Permalinks, feeds, `wp-sitemap.xml`, `robots.txt` | Yes |
| PHP plugins, classic PHP themes | **No** |

Where each WordPress concept lives in Pressbase: the [WordPress → Pressbase map](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/architecture/wordpress-mapping.md).

## More

- [REST API](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/architecture/rest-api.md)
- [People: application passwords](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/architecture/people.md#application-passwords)
- [AI client and Abilities API](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/architecture/ai.md)
- [ADR 0006: WordPress-compatible REST](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/adr/0006-wordpress-compatible-rest.md)
