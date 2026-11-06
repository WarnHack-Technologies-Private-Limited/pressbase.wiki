# Pressbase

Pressbase is an open-source alternative to WordPress, written in TypeScript. It has a Node.js core (Hono), a Next.js admin and public site, and stores data in PostgreSQL or in a built-in database (PGlite). It speaks WordPress's REST API, runs WordPress block themes unchanged, installs plugins at runtime without a rebuild, and can move a site over from WordPress. It ships with a `pressbase` command line, similar to wp-cli.

![Studio, Pressbase's visual site editor, editing a page for Mobile](https://raw.githubusercontent.com/WarnHack-Technologies-Private-Limited/pressbase/main/docs/assets/screenshots/studio-responsive.png)

## Who it's for

- **Site owners and writers** who want a calm admin that feels familiar if they've used WordPress.
- **Agencies and developers** who want typed APIs, containers and managed PostgreSQL, and headless use.
- **Plugin and theme authors** who know WordPress hooks and block themes.
- **WordPress users who want to move**, keeping their content, users and URLs.

More in the [vision](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/vision.md).

## Status

Pressbase is a **developer preview**. Releases v0.1 to v0.7 are done: content, the block editor, block themes and the public site, plugins, migration from WordPress, the CLI, Pressbase SEO and an optional AI client.

**v0.8, "Studio", is in progress.** Studio, the visual site editor at `/admin/studio`, is on `main`, along with building a site from a prompt with AI. Starter sites, exporting a site as a block theme, Openverse images, an AI evaluation suite and a performance budget are still to come. See the [Roadmap](Roadmap).

Pressbase is an independent project. It isn't affiliated with or endorsed by the WordPress Foundation or Automattic; "WordPress" is their trademark.

## Start here

| I want to… | Read |
| --- | --- |
| Try it on my computer | [Installation](Installation) |
| Set it up on a server | [Installation](Installation), then [Configuration](Configuration) |
| Edit my site visually | [Studio guide](Studio) |
| Build a site from a description | [Building a site with AI](Building-a-Site-with-AI) |
| Move a WordPress site | [Moving from WordPress](Moving-from-WordPress) |
| Change how the site looks | [Themes](Themes) |
| Add features | [Plugins](Plugins) |
| Script it from a terminal | [CLI](CLI) |
| Use the API | [REST API and WordPress compatibility](REST-API) |
| Get unstuck | [FAQ](FAQ), [Troubleshooting](Troubleshooting) |
| Help build it | [Contributing](Contributing) |

The full technical documentation lives in the repository, next to the code: [docs/README.md](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/README.md). When the wiki and the docs disagree, the docs are right.
