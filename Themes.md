# Themes

Pressbase runs **WordPress block themes**: a `theme.json`, HTML templates and parts, and patterns. It reads the theme's files directly and never runs its PHP. Classic PHP themes aren't supported.

## The Pressbase theme

![Switching the Pressbase theme between Default and Midnight in Appearance → Styles](https://raw.githubusercontent.com/WarnHack-Technologies-Private-Limited/pressbase/main/docs/assets/screenshots/styles.gif)

The **Pressbase** theme is the default and the only bundled theme. It's a real WordPress block theme, so it runs in WordPress too.

- **Looks:** Paper (the default) and Midnight, a dark look. Plus a Violet colour set and a Grotesk type set, which you can combine with either.
- **Type:** Platypi for headings, Manrope for text, Fira Code for code.
- **Patterns:** including a full **Landing page** (hero, features, steps, testimonials, team, pricing, questions and answers, call to action), offered when you create a page.
- **Motion, in CSS only:** scroll-in reveals, glass, gradients and a marquee, as block styles. No theme JavaScript, and no motion for visitors who ask for less.
- **Home page:** follows Settings → Reading (latest posts, or a page you choose).

Details are in the theme's [README](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/themes/pressbase/README.md).

## Changing how your site looks

- **Appearance → Styles:** pick a style variation and change colours and type, with a live preview of the home page before you save.
- **Studio's Styles panel:** the same, plus spacing, corners, buttons, styles per block, Additional CSS and the style book, all in your draft. See the [Studio guide](Studio#styles-and-the-style-book).
- **Appearance → Menus:** the header menu.

Choosing a style variation writes it into your site's own styles. Switching to another theme and back keeps each theme's saved styles.

## Using other block themes

Any WordPress block theme that keeps its logic in `theme.json`, templates and patterns should work. Twenty Twenty-Five, which Pressbase bundled until v0.7, can be uploaded like any other.

### Upload a theme

**Appearance → Themes → Upload theme**, then choose the theme's `.zip`. Then **Activate** it.

The upload is checked before anything is written:

- it must be a safe archive, up to the upload limit and at most 32 MB;
- it needs a `style.css` with a `Theme Name`;
- it must be a **block theme**, with `templates/index.html`. A classic theme (`index.php` only) is refused with a message saying why.

If a theme with the same folder name is installed, Pressbase asks whether to replace it. Replacing the active theme keeps it active.

Uploading a theme needs the `install_themes` capability (administrators).

### Delete a theme

**Delete** in a theme card's menu. You can't delete the active theme, its parent, or the bundled Pressbase theme. The theme's saved styles are kept, so reinstalling it brings them back.

### From the terminal

```bash
pnpm pressbase theme list
pnpm pressbase theme install my-theme.zip --activate
pnpm pressbase theme activate pressbase
pnpm pressbase theme delete my-theme
```

`--force` replaces a theme already installed in the same folder.

### Only install themes you trust

A theme's PHP never runs, but its templates, patterns, CSS and JavaScript reach every visitor. A template can contain a script.

## What works and what doesn't

| Works | Doesn't (yet) |
| --- | --- |
| `theme.json` (schema 2 or 3): presets, global styles, layout, fonts | Anything in `functions.php` beyond what Pressbase knows a theme does there |
| Templates, template parts, the WordPress template hierarchy | Classic PHP themes |
| Style variations: full, colour-only and typography-only | Block bindings, post formats |
| Block style variations and section styles | Duotone, per-device layout |
| Patterns in `patterns/*.php`, using a small safe subset of PHP that Pressbase interprets | Patterns using other PHP: skipped with a warning in the log |
| Child themes | `add_editor_style()`: the editor doesn't load theme styles |

## Building a theme for Pressbase

1. A folder with `style.css` (at least `Theme Name`) and `templates/index.html`.
2. `theme.json`, `parts/*.html`, `templates/*.html` named after the template hierarchy.
3. Patterns as `patterns/*.php` using the supported PHP subset, or plain block markup.
4. Zip it and upload it, or copy the folder into `<data folder>/themes/`.

Full details: [Themes and the public site](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/architecture/themes.md#building-a-pressbase-compatible-block-theme).

## More

- [Themes and the public site](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/architecture/themes.md)
- [ADR 0025: theme install and delete](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/adr/0025-theme-install-and-delete.md)
- [Patterns and slots](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/architecture/patterns.md)
