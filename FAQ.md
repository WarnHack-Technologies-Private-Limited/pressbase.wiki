# FAQ

### Is Pressbase a fork of WordPress?

No. It's a new codebase in TypeScript: a Node.js core (Hono), Next.js apps and PostgreSQL. It keeps WordPress's ideas and names: posts and post types, taxonomies, meta, roles and capabilities, options, actions and filters, block markup and the REST API. When it ports WordPress behaviour, the code names the WordPress function it follows. It also uses WordPress's own Gutenberg packages for the block editor.

### Do WordPress plugins work?

**PHP plugins don't.** Pressbase doesn't run PHP, and running PHP plugins is a [non-goal](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/vision.md#non-goals).

What does carry over:

- **Plugin data**, when you migrate from the database: post meta, including Yoast SEO and Rank Math fields, stays as it was.
- **Ideas and hook names.** Pressbase plugins are JavaScript and use WordPress's hook names, so porting one is familiar work.
- **SEO.** Pressbase SEO reads and writes Yoast SEO's fields, and imports Rank Math and All in One SEO data.

See [Plugins](Plugins).

### Do WordPress themes work?

**Block themes do**, unchanged: `theme.json`, HTML templates and parts, and patterns. Pressbase reads the files and never runs their PHP. **Classic PHP themes don't**, and are refused on upload. See [Themes](Themes).

### Can I move my WordPress site?

Yes, from an export file (Tools → Import) or straight from the WordPress database with `pressbase migrate wordpress`, which keeps users' passwords. See [Moving from WordPress](Moving-from-WordPress).

### Do I need PostgreSQL?

For a real site, yes (14 or newer). To try Pressbase, choose the **built-in database** in the installer: it runs PostgreSQL in-process (PGlite) and needs no server. It's not meant for live sites, and only one process can use it at a time. MySQL isn't supported.

### Is AI required?

No. AI is off until an administrator turns it on and adds their own API key. Everything else works without it. See [Building a site with AI](Building-a-Site-with-AI).

### Which AI providers are supported?

Anthropic (Claude) ships with Pressbase. Plugins can register other providers.

### Will AI publish anything or make things up?

No. AI changes go into your draft, and only you publish. Facts it doesn't have from you become visible placeholders, and that's enforced in code. See [What AI will never do](Building-a-Site-with-AI#what-ai-will-never-do).

### What's the licence?

GPL-2.0-or-later, the same as WordPress. That keeps it compatible with the Gutenberg packages and the theme ecosystem. Contributions are licensed the same way. See [ADR 0004](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/adr/0004-gpl-license.md).

### Where can I host it?

Anywhere that runs Node.js 22.12+ or a Docker container, with a PostgreSQL database. There's no PHP, no MySQL and no web server configuration. The Docker image exposes one port (3000). See [Installation](Installation).

If you run several core processes against one database, run background jobs in only one of them (`PRESSBASE_WORKER=off` on the others), and restart the others after activating a plugin. One-click deploy templates are planned for v1.0.

### Is it ready for production?

It's a developer preview. v1.0, the stable release, will bring a security audit, an accessibility audit, a performance budget and a frozen plugin API. See the [Roadmap](Roadmap).

### Can I use it headless?

Yes. The `wp/v2` REST API matches WordPress's, so headless front ends built for WordPress keep working. See [REST API](REST-API).

### Is it translated?

The admin uses WordPress's translation files (`.po`/`.mo`). WordPress's language packs install from Settings → General. Pressbase's own strings are translated in the repository; see [Translating Pressbase](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/development/translating.md).

### Is there multisite?

No. It's on the roadmap's "Later" list.

### How do I report a security problem?

Follow [SECURITY.md](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/SECURITY.md). Don't open a public issue.
