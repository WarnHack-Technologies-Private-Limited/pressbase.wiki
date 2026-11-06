# Roadmap

Each release has a theme and a clear finish line. The full, current roadmap is [docs/roadmap.md](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/roadmap.md); this page is a summary.

## Done

| Release | Theme | Highlights |
| --- | --- | --- |
| v0.1 | Foundation | Monorepo, hooks, the WordPress data model on PostgreSQL, the web installer, sessions, roles and capabilities |
| v0.2 | Content core | Posts, pages, taxonomies, queries, media, comments, users, application passwords, password reset |
| v0.3 | Block editor | Gutenberg in the admin, server-side block parsing and rendering, patterns, autosave |
| v0.4 | Themes and the public site | Block themes rendered unchanged, page cache, global styles, menus, feeds and sitemaps, the Docker image |
| v0.5 | Plugins | Runtime plugins without a rebuild, permissions, admin extensions, jobs and cron, `create-pressbase-plugin` and the SDK |
| v0.6 | Migration and tooling | WXR import and export, migration from a WordPress database, the `pressbase` CLI, translations, Site Health |
| v0.7 | First-party plugins | Pressbase SEO, the AI client and Abilities API, plugin blocks |

## In progress: v0.8, Studio

The visual site builder with AI. Plan: [the visual site builder and building with AI](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/plans/visual-site-builder.md). Issues: the [v0.8: Studio milestone](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/milestone/1).

**On `main`:**

- The Pressbase theme as the new default, and theme upload and delete.
- [Studio](Studio): pages, the header and footer edited in place, Elements, Sections, Swap layout, Layers, Styles and the style book, Simple and Advanced modes, the command palette, History, responsive editing, the right-click menu, canvas handles, and the "Before you publish" checklist.
- Changesets: one draft across pages, parts, styles and menus, with Preview, Publish and Discard.
- [Building a site with AI](Building-a-Site-with-AI): prompt to site, the AI panel with Keep and Undo, and Ask AI.
- The pattern library, the design generator and quality checks.

**Still to come:**

| Issue | What |
| --- | --- |
| [#51](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/issues/51) | Starter sites: six kits and the importer |
| [#52](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/issues/52) | Export the site as a block theme (`.zip`) |
| [#58](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/issues/58) | Openverse image search in the media picker and for AI |
| [#64](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/issues/64) | An AI evaluation suite |
| [#65](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/issues/65) | Studio end-to-end tests and an accessibility audit |
| [#66](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/issues/66) | A performance budget for generated sites (Lighthouse) |
| [#67](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/issues/67) | Docs for Studio: user guide, architecture, screenshots and a demo |

## Next: v1.0, Stable

- A security audit, an accessibility audit and a performance budget.
- A frozen plugin API, with semantic versioning from then on.
- An official Docker image and one-click deploy templates.

## Also planned

- The next first-party plugins: Forms, Anti-spam, Analytics, Backups and Security (order to be decided).
- An S3-compatible media storage adapter.

## Later

- Multisite.
- Real-time collaborative editing.
- An MCP server on top of the Abilities API, so AI agents can work on a site within capability checks.
