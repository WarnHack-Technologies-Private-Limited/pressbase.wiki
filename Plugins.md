# Plugins

Pressbase plugins are JavaScript modules that use WordPress-style actions and filters. You install and activate them at runtime, as in WordPress, with no restart and no rebuild.

**WordPress's PHP plugins don't run in Pressbase.** Pressbase plugins are written for Pressbase, though they use the same hook names and ideas.

![The Plugins screen](https://raw.githubusercontent.com/WarnHack-Technologies-Private-Limited/pressbase/main/docs/assets/screenshots/plugins.png)

## Using plugins

- **Install:** Plugins → Upload plugin, then choose the plugin's `.zip`. The archive is checked first (safe paths, no links, size limits, a valid `plugin.json`).
- **Activate:** Pressbase shows the **permissions** the plugin asks for. You confirm them, then it activates.
- **Deactivate** and **Delete:** as in WordPress. Deleting runs the plugin's uninstall step. Bundled plugins can be deactivated but not deleted.

Installing needs `install_plugins`; activating needs `activate_plugins`. Both belong to administrators.

To update a plugin today, delete it and upload the new version. In-place updates aren't built yet.

### Permissions

| Permission | Means | Enforced |
| --- | --- | --- |
| `database` | Raw SQL and the plugin's own tables | Yes |
| `options` | Read and write any site option | Yes |
| `network` | Outgoing network connections | No: declared and shown only |
| `filesystem` | Files outside the plugin's folder | No: declared and shown only |

### Only install plugins you trust

Plugins run inside Pressbase's core process with full access, as PHP plugins do in WordPress. Permissions help you review a plugin; they aren't a sandbox. Treat the right to install plugins as equal to server access.

### When a plugin breaks

A broken plugin shouldn't take the site down:

- If activation fails, the plugin stays inactive and the error is shown on the Plugins screen.
- If a plugin fails to load at startup, it's deactivated and the rest of the site boots.
- If one of its hooks or routes throws, the error is logged and the plugin's last five errors are shown in the admin.

## Bundled plugins

### Pressbase SEO

The first first-party plugin. Activate it in **Plugins**.

![Editing a post with the SEO tab open](https://raw.githubusercontent.com/WarnHack-Technologies-Private-Limited/pressbase/main/docs/assets/screenshots/seo-editor.png)

- An **SEO** tab in the editor: search and social previews, title and description with variables (`%%title%% %%sep%% %%sitename%%`), a focus keyphrase and short checks that say why they matter.
- On every page: canonical URLs, robots rules, Open Graph and X cards, and one schema.org graph.
- XML sitemaps, breadcrumbs (a block), `robots.txt` additions, an optional `llms.txt`, and IndexNow.
- **Tools → SEO:** redirects (301, 302, 307, 410) and a 404 log. Rank Math and All in One SEO imports.
- **Yoast-compatible:** it reads and writes Yoast SEO's own fields, so a site moved from WordPress keeps its search appearance.
- Optional AI suggestions for titles, descriptions and alt text, when AI is on.
- `pressbase pressbase-seo audit` from the CLI.

Full details: the plugin's [README](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/plugins/pressbase-seo/README.md).

### Daily Tips

A small example plugin in plain JavaScript, with no build step. It shows the extension points in use.

## Plugins from the terminal

```bash
pnpm pressbase plugin list
pnpm pressbase plugin install my-plugin.zip --activate
pnpm pressbase plugin activate pressbase-seo
pnpm pressbase plugin deactivate my-plugin
pnpm pressbase plugin delete my-plugin
```

Activating a plugin that asks for permissions asks you to agree; `--yes` agrees. See [CLI](CLI).

## Writing a plugin

Start with the scaffolder:

```sh
npx create-pressbase-plugin reading-time
cd reading-time
npm install
npm run build
npm run pack      # → reading-time-0.1.0.zip
```

You get a TypeScript plugin with a `plugin.json` manifest, an example hook, a stylesheet, two REST routes and an optional database table. Upload the `.zip` in Plugins.

A plugin can add:

- actions and filters, with typed hook names;
- admin pages, settings, editor sidebars and blocks;
- columns in the posts list;
- REST routes, cron jobs, background jobs and database tables;
- output in the public page's `<head>` and footer;
- CLI commands and abilities that AI can call.

Types come from `@pressbase/plugin-sdk`.

- [Writing plugins](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/development/writing-plugins.md): scaffold, build, test and ship.
- [Plugins](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/architecture/plugins.md): the full API, `plugin.json`, the lifecycle and the security model.
- [Hooks](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/architecture/hooks.md): the hooks core fires.
- [Pressbase SEO](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/architecture/seo-plugin.md): how a real plugin is built on the public API.

## Coming later

Forms, Anti-spam, Analytics, Backups and Security are the next first-party plugins. See the [first-party plugins plan](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/plans/first-party-plugins.md).
