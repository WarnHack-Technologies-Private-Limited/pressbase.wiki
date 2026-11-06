# Contributing

Contributions of every size are welcome: code, design, docs, translations and testing. The full guide is [CONTRIBUTING.md](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/CONTRIBUTING.md). Everyone who takes part follows the [Code of Conduct](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/CODE_OF_CONDUCT.md).

## Ways to help

- **Try it and report what breaks.** A bug report with steps to reproduce is a real contribution.
- **Pick up an issue.** [`good first issue`](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/labels/good%20first%20issue) issues are scoped for newcomers.
- **Write a plugin.** See [Plugins](Plugins#writing-a-plugin).
- **Translate the admin.** See [Translating Pressbase](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/development/translating.md).
- **Design.** Read the [design principles](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/design/principles.md), then critique a screen in an issue labelled `design`.
- **Docs.** If something confused you, fix the doc that should have explained it.

## Set up

```bash
git clone https://github.com/WarnHack-Technologies-Private-Limited/pressbase.git && cd pressbase
corepack enable          # once: the pinned pnpm version
pnpm install
pnpm dev                 # core on :4000, admin on :3000, public site on :3001
```

You need Node.js 22.12+ (24 recommended). Tests run on an embedded PostgreSQL, so you don't need a database server. More in [Installation](Installation) and [Getting started](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/development/getting-started.md).

## Run the checks yourself

**There's no CI workflow that runs these checks on GitHub.** Run them locally before you open a pull request:

```bash
pnpm lint          # Biome: formatting and lint (pnpm format fixes most issues)
pnpm typecheck
pnpm test          # Vitest: unit and API tests
pnpm build         # production builds, needed for the browser tests
pnpm e2e           # Playwright browser tests
```

For the browser tests, install Chromium once:

```bash
pnpm --filter @pressbase/e2e exec playwright install chromium
```

Or use an installed Chrome: `E2E_CHROME=/usr/bin/google-chrome pnpm e2e`. Stop `pnpm dev` first; the tests start their own servers on a fresh data folder. See [Testing](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/development/testing.md).

To run one package's tests: `pnpm --filter @pressbase/core test`.

## Workflow

1. Small fix? Open a pull request. New feature or behaviour change? Open an issue first, so we agree on the approach.
2. Fork, then branch from `main`: `feat/posts-list`, `fix/login-rate-limit`, `docs/hooks-guide`.
3. Make the change, with tests. Every bug fix comes with a test that fails without it.
4. Run the checks above.
5. Commit with [Conventional Commits](https://www.conventionalcommits.org/): `feat(core): add posts endpoint`, `fix(admin): keep focus on error`.
6. Open a pull request and fill in the template.

## What a good pull request includes

- **Tests.** Core features get API tests in `apps/core/src/*.test.ts`; pure logic gets unit tests next to the code.
- **Docs, in the same pull request.** If behaviour, an API, a hook or a setting changes, update the matching page in `docs/`. Docs that drift are worse than no docs. If a screen in `docs/assets/screenshots/` changes, update the image too.
- **Migrations.** After changing `packages/db/src/schema.ts`, run `pnpm db:generate` and commit the SQL. Never edit a released migration.
- **UI changes:** screenshots in light and dark mode and at a narrow width, keyboard and screen-reader checks against the [accessibility checklist](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/design/accessibility.md), and the existing tokens and components.
- **WordPress parity.** When you port WordPress behaviour, name the WordPress source file or function in a comment.

## Architecture Decision Records

For an architectural change (a new dependency, schema design, the plugin or theme API, the security model, anything expensive to reverse), write an ADR in your pull request. Copy [the template](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/adr/template.md) to `docs/adr/NNNN-short-title.md` with the status *Proposed*. ADRs are never rewritten; a new one supersedes an old one. See the [ADR index](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/adr/README.md).

## Coding conventions

Strict TypeScript, no `any` outside tests, inputs validated with zod, WordPress names for hooks, options, REST fields and error codes. REST errors use WordPress's shape. All business logic lives in `apps/core`; the admin only calls the REST API. See [Conventions](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/development/conventions.md).

## Where things are

| Path | What |
| --- | --- |
| `apps/core` | The core server (Hono): REST API, content, themes, rendering, plugins, AI |
| `apps/admin` | The admin (Next.js), including Studio |
| `apps/web` | The public site (Next.js), with the page cache |
| `packages/*` | Database schema, hooks, blocks, theme.json, CLI, plugin SDK, patterns, design generator… |
| `plugins/` | Bundled plugins: Pressbase SEO and Daily Tips |
| `themes/` | The bundled Pressbase theme |
| `e2e/` | Playwright browser tests |
| `docs/` | Vision, roadmap, architecture, design system, ADRs and guides |

Start with the [architecture overview](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/architecture/overview.md) and the [WordPress → Pressbase map](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/architecture/wordpress-mapping.md).

## Security

Report security problems as [SECURITY.md](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/SECURITY.md) says, not in a public issue.
