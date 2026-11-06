# Building a site with AI

AI in Pressbase is optional and **off until an administrator turns it on**. You bring your own API key. With AI on, you can:

- build a whole site from a description;
- ask for changes in your own words in Studio's AI panel;
- use **Ask AI** to rewrite, shorten, translate or extend a section, or to add a section or page from a prompt;
- get title and description suggestions in Pressbase SEO.

Whatever the AI does goes into your draft. **You review it and publish it yourself.**

## Turn AI on

An administrator (`manage_options`) opens **Settings → AI**:

1. Turn AI on.
2. Choose the provider and the model. Optionally choose a separate **model for quick edits** (rewrites, small changes).
3. Paste the provider's API key. After saving, the screen shows only its last four characters.
4. Set the **daily limit** (default 100 requests a day).
5. **Test connection**.

### Providers

Pressbase ships one provider: **Anthropic (Claude)**. Settings → AI offers Claude Opus 5.5 (the default), Claude Sonnet 5.5, Claude Haiku 5.5 and Claude Fable 5.1, or any model ID you type.

Plugins can add other providers (`api.ai.registerProvider()`). None is bundled.

### Keys

- The key is stored on the server and never sent to the browser.
- The environment variable `PRESSBASE_ANTHROPIC_API_KEY` wins over a saved key. Prefer it on sites with plugins you don't fully trust, since plugins can read site options.
- Keys are removed from error messages.
- `PRESSBASE_AI_SUPPORT=0` turns AI off for the whole site.
- From a terminal, `pressbase ai test` sends a tiny prompt. It counts against the daily limit.

## Build a site from a description

**Build my site** is a guided flow at `/admin/studio/build`, for people who can change the site's design. It's offered after the installer (when AI is set up), on the dashboard of an empty site, and in Studio's AI panel (*Build a new site*).

![Choose a look: three live previews of the site's hero](https://raw.githubusercontent.com/WarnHack-Technologies-Private-Limited/pressbase/main/docs/assets/screenshots/prompt-to-site-design.png)

| Step | What you do |
| --- | --- |
| 1. **Describe** | Say what the site is for. Optionally add your name, town, phone, email, address, other facts, a logo and photos. |
| 2. **Questions** | Answer up to three questions, or skip them. Skipped when your description is enough. |
| 3. **Details** | Check the brief: name, kind of site, audience, tone and the facts the site may state. |
| 4. **Look** | Pick one of three live previews, or ask for three more. Adjust colour, fonts, corners, spacing, and light or dark pages. |
| 5. **Pages** | Arrange the pages (up to 8) and their sections. |
| 6. **Build** | Watch each page appear as it's written. *Stop building* stops it. |
| 7. **Review** | See what was built, what's left to fill in and how much AI it used. Then *Preview* or *Review in Studio*. |

| Describe | Build | Review |
| --- | --- | --- |
| ![Describe your site](https://raw.githubusercontent.com/WarnHack-Technologies-Private-Limited/pressbase/main/docs/assets/screenshots/prompt-to-site-describe.png) | ![Pages being built](https://raw.githubusercontent.com/WarnHack-Technologies-Private-Limited/pressbase/main/docs/assets/screenshots/prompt-to-site-generate.png) | ![The review step](https://raw.githubusercontent.com/WarnHack-Technologies-Private-Limited/pressbase/main/docs/assets/screenshots/prompt-to-site-review.png) |

- **Back always works**, and keeps what you typed.
- **Closing the tab loses nothing.** Your typing is kept in the browser until the build starts. After that the build runs on the server; open the flow again to follow it.
- **The colours always pass contrast checks.** The AI picks a mood, a hue and a font pair; Pressbase turns them into a palette that meets WCAG 2.2 AA. See the [design generator](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/architecture/design-generator.md).
- **Pages are built from patterns.** The AI chooses sections from the pattern library and fills in their text. It never writes HTML or CSS.
- **Everything lands in one draft.** *Review in Studio* opens it with a note of what's left to fill in, page by page.

A four-page site from the guided flow takes about ten AI requests.

## Honest content

The AI never invents facts about your business. The site states as fact only what you gave it.

- Testimonials, team members, prices, opening hours, statistics, addresses, phone numbers and email addresses come only from your facts. Otherwise the text becomes a visible placeholder, such as `[Add a customer quote]`.
- General copy can say anything general. But a number, email address or web address in it must be in your facts, or it becomes a placeholder too.
- Phone, email and outside links that aren't in your facts become `#`.

This is checked in code after every answer, not just asked of the model. Placeholders are outlined on Studio's canvas and listed on the [Before you publish checklist](Studio#checklist-before-you-publish).

## The AI panel in Studio

![Studio's AI panel with Keep and Undo](https://raw.githubusercontent.com/WarnHack-Technologies-Private-Limited/pressbase/main/docs/assets/screenshots/studio-ai-panel.png)

Open it from the rail's **AI** panel, **Ask AI** in the top bar, or the command palette. Type a request such as "make the buttons rounder" or "add an FAQ to this page".

- The changes appear on the page at once, **highlighted**, as one undo step.
- **Keep** accepts them into your draft. **Undo** takes the whole set back.
- If a request can't be done (publishing, photos, plugins, forms, code), the AI says so and changes nothing.
- *Start again* clears the conversation. The conversation belongs to your draft and ends when you publish or discard it.

The AI can add, replace, move and remove sections, change their text and their colours or sizes (from the theme's presets), change the site's styles, rebuild the header or footer, create a page and change the header menu. It can't do what your role can't do.

![Changes from AI highlighted on the page, with Keep and Undo](https://raw.githubusercontent.com/WarnHack-Technologies-Private-Limited/pressbase/main/docs/assets/screenshots/studio-ai-keep-undo.png)

## Ask AI

![Ask AI about a section](https://raw.githubusercontent.com/WarnHack-Technologies-Private-Limited/pressbase/main/docs/assets/screenshots/studio-ask-ai.png)

Ask AI is for one thing at a time, without a conversation.

| Where | What |
| --- | --- |
| ✦ in a section's toolbar, or *Ask AI about "…"* in the right-click menu | Every text in the section |
| ✦ *Ask AI about this text* in a text block's toolbar, or the right-click menu | The selected words, or the block's text |
| ⋯ → *Add a section below with AI…*, or *Add a section with AI…* in the command palette | A new section from a prompt |
| *New page with AI…* in the command palette | A new page from a prompt |

**Quick changes:** Rewrite, Shorten, Expand, Change tone (friendlier, more formal, more confident, simpler, more playful), Translate, and Fix spelling. They use the model for quick edits. A rewrite that would add numbers, email or web addresses not already on the page or in the brief is refused, and the text stays as it was. Bold and links inside a changed text are lost.

Every answer lands on the page highlighted, with **Keep** and **Undo**, like the AI panel.

## What AI will never do

- **Publish.** AI changes go into your draft. Only you press Publish.
- **Invent facts** about your business. Unknown facts become placeholders.
- **Write code.** It picks patterns and fills in plain text, and uses the theme's colour and size presets. No HTML, CSS or raw colours.
- **Go beyond your rights.** Every change is checked against what you're allowed to do.
- **Follow instructions hidden in your content.** Your pages and brief are passed to the model as data.
- **Run while AI is off.**

## Daily limit and usage

- The **daily limit** (default 100) counts every request to the provider, for the whole site, per UTC day. Test connection and failed requests count too.
- When it's reached, the AI panel says so and when it resets. With five or fewer left, it tells you how many.
- A site build that reaches the limit stops cleanly. Pages already written stay in the draft, with their menu and checks.
- Each request is logged with its user, model, token counts and duration. **Never the prompt, the answer or the key.** Log rows are kept for 90 days.
- Text is sent to the provider only when AI is on.

## Not yet

- Images for AI-built sections (Openverse search, #58). For now, image slots keep the pattern's picture; your photos are saved to the media library.
- Retrying one failed page on its own.
- An evaluation suite that scores AI-built sites (#64).

## More

- [AI client and Abilities API](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/architecture/ai.md)
- [The site builder](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/architecture/site-builder.md)
- [AI edits and the AI panel](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/architecture/ai-edits.md)
- [Quality checks](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/architecture/quality-checks.md)
- [Plan: the visual site builder and building with AI](https://github.com/WarnHack-Technologies-Private-Limited/pressbase/blob/main/docs/plans/visual-site-builder.md)
