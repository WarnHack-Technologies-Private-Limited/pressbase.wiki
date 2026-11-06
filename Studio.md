# Studio guide

Studio is Pressbase's visual site editor. You edit your pages in the real theme, with the header and footer in place. Every change goes into a draft; nothing reaches visitors until you press **Publish**.

![Studio, editing the home page](https://raw.githubusercontent.com/WarnHack-Technologies-Private-Limited/pressbase/main/docs/assets/screenshots/studio-light.png)

Studio is part of v0.8, which is still in progress. This guide covers what's on `main`. The technical reference is [docs/architecture/studio.md](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/architecture/studio.md).

## Opening Studio

- **Design → Studio** in the admin menu, or go to `/admin/studio`.
- **Edit with Studio**: a row action on each page in *Pages*, and a button in the post editor's top bar.
- `/admin/studio?page=<id>` opens a given page. Without it, Studio opens the home page.

**Who can use it:** people who can change the site's design (`edit_theme_options`, administrators by default) can edit everything. People who can edit pages but not the design (editors, by default) can open Studio to work on pages. For them the header, footer and styles are locked, and Studio says why.

## The screen

| Part | What it does |
| --- | --- |
| **Top bar** | Back to the dashboard, the page picker, Desktop / Tablet / Mobile, undo and redo, *Find* (the command palette), *Ask AI*, whether the draft is saved, *Preview* and *Publish*. |
| **Left rail** | Nine panels: Pages, Elements, Sections, Layers, Styles, Media, AI, History and Checklist. The open one sits beside the canvas. Escape closes it. |
| **Canvas** | The page in its template, in the active theme. Click to edit. |
| **Breadcrumb** | Site › Page › Section › Block for what's selected. Click a step to select that level. |
| **Inspector** | Settings for the selection, in Content, Style and Layout tabs. With nothing selected, the page itself, including its template. At its foot, Simple or Advanced. |

The Media panel is a placeholder for now; image search arrives with Openverse support (#58).

## Editing on the canvas

Click any text to type. Select a block to see its settings in the inspector. Undo and redo cover every edit on the screen.

### The header and footer

![Editing the header, with its outline, label and the note over the canvas](https://raw.githubusercontent.com/WarnHack-Technologies-Private-Limited/pressbase/main/docs/assets/screenshots/studio-header.png)

The header and footer are edited in place. Hovering one outlines it with a label such as *Header · all pages*. Before you change anything, Studio reminds you that it's on every page.

Once a part differs from the theme's design, its settings offer **Reset to theme**.

### Sections and the section toolbar

Hover a section (a top-level part of the page) to get its toolbar:

| Button | Does |
| --- | --- |
| ↑ / ↓ | Move the section up or down |
| ⧉ | Duplicate it |
| ‹ 2/5 › | Swap layout (below) |
| ✦ | Ask AI about the section ([Building a site with AI](Building-a-Site-with-AI#ask-ai)) |
| ⋯ | Select the section, add a section above or below, add one with AI, remove it |

*＋ Add section* buttons above and below a section open the Sections panel at that place.

### The right-click menu

![The right-click menu on a heading](https://raw.githubusercontent.com/WarnHack-Technologies-Private-Limited/pressbase/main/docs/assets/screenshots/studio-context-menu.png)

Right-click a block, or press Shift+F10 with a block selected:

- **Copy** and **Paste**. Paste puts the block after the selected one, or after its section when a section was copied.
- **Paste style**: the copied block's look on this one, as one undo step. It only copies styles the block can show.
- **Duplicate** and **Delete**.
- **Save as section…**: saves the block as a pattern, synced or not. It's listed under *Saved sections* in the Sections panel. This is saved straight away, outside the draft, as WordPress saves patterns.
- **Ask AI…** about the text or the section.

Only actions that apply to the block are listed. Shift+right-click keeps the browser's own menu.

### Handles on the canvas

![Spacing handles on a selected section](https://raw.githubusercontent.com/WarnHack-Technologies-Private-Limited/pressbase/main/docs/assets/screenshots/studio-handles.png)

- **Spacing:** a selected section, group or column shows handles for its padding (blue, inside) and margin (amber, outside). Drag one to change it. In Simple mode it snaps to the theme's spacing sizes; in Advanced it moves in pixels.
- **Columns:** with a Columns block selected, drag the gap between two columns to resize them. Widths snap to common fractions such as 1/3 and 2/3.
- Each handle also works from the keyboard with the arrow keys.

## The panels

### Pages

![The Pages panel, with a new page nested under another](https://raw.githubusercontent.com/WarnHack-Technologies-Private-Limited/pressbase/main/docs/assets/screenshots/studio-pages.png)

- Click a page to open it.
- **Add page**: type a title. The page opens on the canvas, marked *New*.
- **Rename**, **reorder** and **nest** pages: drag them, use the ⋯ menu, or Alt and the arrow keys.
- ⋯ → **Make this the home page** (needs `manage_options`).
- Choose a page's **template** in the inspector, with nothing selected.

All of these are draft changes until you publish. Removing pages isn't in Studio yet.

### Elements

![The Elements panel, with an image dragged into an empty column](https://raw.githubusercontent.com/WarnHack-Technologies-Private-Limited/pressbase/main/docs/assets/screenshots/studio-elements.png)

Blocks as large tiles, grouped into Text, Media, Layout, Site and Plugins, with a search box. Click a tile to add the block after the selection, or drag it onto the page. An empty column or group lights up when you drag over it.

### Sections

![The Sections panel](https://raw.githubusercontent.com/WarnHack-Technologies-Private-Limited/pressbase/main/docs/assets/screenshots/studio-sections.png)

Ready-made sections: heroes, features, services, pricing, testimonials, team, questions and answers, contact, opening hours, galleries, calls to action and more. Pressbase's own library comes first, then the theme's, then plugins'. Pick a category or search, then click or drag a section onto the page. Your saved sections are listed last.

### Swap layout

![Swap layout on a hero section](https://raw.githubusercontent.com/WarnHack-Technologies-Private-Limited/pressbase/main/docs/assets/screenshots/studio-swap.png)

‹ 2/5 › in the section toolbar (and at the top of the inspector) changes a section to another layout of the same kind. Your text, links and images move across. If the new layout has less room, nothing is lost: the inspector lists what's kept, and swapping back restores it. Each swap is one undo step.

### Layers

![Layers: the page as a tree](https://raw.githubusercontent.com/WarnHack-Technologies-Private-Limited/pressbase/main/docs/assets/screenshots/studio-layers.png)

Everything on the page as a tree. Selecting a row selects the block, and the other way round. Drag rows to reorder and nest, or use Alt and the arrow keys. Under the tree you can give the selected block a name and choose which devices it shows on.

### Styles and the style book

![The Styles panel's Colours screen](https://raw.githubusercontent.com/WarnHack-Technologies-Private-Limited/pressbase/main/docs/assets/screenshots/studio-styles.png)

The site's design, for the whole site:

- **Looks**: the theme's style variations.
- **Colours** and **Fonts**.
- **Spacing and corners**: space between blocks and at the page edges, and corner roundness for the whole site.
- **Buttons**: colours, corners and size.
- **Blocks**: styles for each kind of block, such as every Quote.
- **Additional CSS**: Advanced mode only, and only for people allowed to write CSS.

Changes show on the canvas as you make them and go into the draft.

![The style book](https://raw.githubusercontent.com/WarnHack-Technologies-Private-Limited/pressbase/main/docs/assets/screenshots/studio-style-book.png)

**Open the style book** shows every kind of block in your site's styles. Click an example to change how that block looks everywhere. Escape closes it.

### AI

Ask for changes in your own words. See [Building a site with AI](Building-a-Site-with-AI#the-ai-panel-in-studio).

### History

![History: this session's steps, then published versions](https://raw.githubusercontent.com/WarnHack-Technologies-Private-Limited/pressbase/main/docs/assets/screenshots/studio-history.png)

- **This session**: every step since the page opened, in plain words (*Changed heading text*, *Added section "Pricing"*). Click a step to go back or forward to it.
- **Published versions** of the page and of the site's styles. *Preview* shows one; *Restore* puts it in your draft, to publish like any change.

History starts again when you open another page.

### Checklist: "Before you publish"

![The Checklist panel](https://raw.githubusercontent.com/WarnHack-Technologies-Private-Limited/pressbase/main/docs/assets/screenshots/studio-checklist.png)

The checklist looks at every page and part in your draft and lists:

- **placeholders to fill in**, such as `[Add a customer quote]`, and buttons that link nowhere;
- **images to choose**;
- **checks that failed**: text that's hard to read against its background, missing image descriptions (alt text), heading problems, broken blocks.

Click an item to open its page and select its block. Blocks holding a placeholder are outlined in amber on the canvas (visitors never see the outline). *Check again* re-runs the checks.

If anything is left when you publish, Studio asks first and names what's left. You can still publish.

## Simple and Advanced

| Simple | Advanced |
| --- | --- |
| ![Simple mode](https://raw.githubusercontent.com/WarnHack-Technologies-Private-Limited/pressbase/main/docs/assets/screenshots/studio-simple.png) | ![Advanced mode](https://raw.githubusercontent.com/WarnHack-Technologies-Private-Limited/pressbase/main/docs/assets/screenshots/studio-advanced.png) |

A switch at the foot of the inspector. Studio remembers your choice.

- **Simple** (the default): the theme's colours, font sizes and spacing, alignment, hiding on a device, and Swap layout.
- **Advanced** adds any colour or size, units, line height and letter spacing, borders, shadows, hover and focus colours for buttons, and Additional CSS.

When a block has more settings in Advanced, Simple says so, with a button to switch.

## Responsive editing

![Editing for Mobile: a heading's font size changed for phones only](https://raw.githubusercontent.com/WarnHack-Technologies-Private-Limited/pressbase/main/docs/assets/screenshots/studio-responsive.png)

Desktop, Tablet and Mobile in the top bar resize the canvas to the theme's breakpoints.

- On **Tablet** or **Mobile**, style changes apply to that size only. The inspector lists what's changed for that size, each with a reset.
- Values carry down: a Tablet change also applies on Mobile, unless Mobile has its own.
- **Show on** (Desktop, Tablet, Mobile checkboxes) hides a block on some sizes.
- Text and content are the same on every size. The Styles panel's site-wide styles also have one value for every size.

## The draft: Preview, Publish and Discard

![The Publish list: two changes, each with an undo button](https://raw.githubusercontent.com/WarnHack-Technologies-Private-Limited/pressbase/main/docs/assets/screenshots/studio-publish.png)

Studio never changes the live site on its own. Every edit, in any panel, goes into **your draft** (a *changeset*): one draft across pages, the header and footer, styles, menus and the site title and logo. The top bar says *Saving…*, *Draft saved* or *Couldn't save. Try again*.

| Action | What it does |
| --- | --- |
| **Preview** | Opens the page with your draft in a new tab. *Back to Studio* returns. |
| **Publish N** | Lists the N changes in plain words (*Footer · On every page*, *About us · Page*), each with an undo button. *Publish N changes* makes them all live together. |
| **Undo one change** | The undo button next to a change in the Publish list takes it out of the draft. |
| **Discard all** | Asks first, then throws the whole draft away. |

Your draft is kept when you leave. When you come back, Studio reopens it and says how many changes aren't published. If someone published one of the same pages in the meantime, a note warns you that publishing would replace their version.

Each person has their own draft.

## Keyboard shortcuts

| Keys | Does |
| --- | --- |
| ⌘K / Ctrl+K | Open the command palette (from anywhere, the canvas included) |
| Ctrl/⌘+Z | Undo |
| Ctrl/⌘+Shift+Z or Ctrl+Y | Redo |
| Shift+F10 or the context-menu key | Open the right-click menu for the selected block |
| Alt+arrow keys | Move a page (Pages panel) or a block (Layers) |
| Arrow keys | Move between blocks on the canvas; move a spacing or column handle |
| Shift+arrow keys | Move a handle in bigger steps (Advanced) |
| Enter | Start editing the selected block |
| Escape | Stop editing, close a panel, dialog or menu |

The first Tab stop is *Skip to the page*.

### The command palette

![The command palette](https://raw.githubusercontent.com/WarnHack-Technologies-Private-Limited/pressbase/main/docs/assets/screenshots/studio-command-palette.png)

Press ⌘K / Ctrl+K, or *Find* in the top bar, and type. It can:

- undo, redo, preview, publish, discard, or go back to the dashboard;
- open any page, or any panel;
- add a section or a block by name;
- swap the selected section's layout;
- ask AI for a change, or keep or undo the last AI changes;
- switch between Simple and Advanced, and between Desktop, Tablet and Mobile.

## Small screens and dark mode

| Dark | Phone |
| --- | --- |
| ![Studio in dark mode](https://raw.githubusercontent.com/WarnHack-Technologies-Private-Limited/pressbase/main/docs/assets/screenshots/studio-dark.png) | ![Studio on a phone](https://raw.githubusercontent.com/WarnHack-Technologies-Private-Limited/pressbase/main/docs/assets/screenshots/studio-mobile.png) |

Studio follows the admin's light or dark mode. Under 900px wide, the inspector becomes a drawer opened by *Settings* in the top bar. Under 600px, the rail shows icons only. Animations stop when your system asks for reduced motion.

## Not in Studio yet

- Editing a page's featured image, excerpt or address (⋯ → *Edit details in Pages* opens the classic screen).
- Removing pages, and making a new page the home page before it's published.
- Editing the template itself (the page title, layout groups).
- Per-device values in the Styles panel, gradients, duotone and a font library.
- Undoing changes to the site title, tagline, logo or menu items with Ctrl+Z. Undo them from the Publish list instead.
- The Media panel and Openverse images (#58), starter sites (#51) and exporting the site as a block theme (#52).

The full list is in [Studio: Not yet](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/architecture/studio.md#not-yet).
