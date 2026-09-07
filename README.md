# website-templates

A Claude Code skill that turns one sentence into a finished small-business
website, plus the template system it builds from.

```
> a site for my coffee shop
```

That is the whole input. The skill asks about five things it can't guess,
picks a theme, assembles the page, and writes
`sites/roberts-coffee-cafe/index.html` — ready to publish.

**[See the example output →](sites/roberts-coffee-cafe/index.html)**

## What's here

| Path | What it does |
|---|---|
| `.claude/skills/site-builder/SKILL.md` | The skill. Intake, theme and section selection, the rules that don't bend. |
| `.claude/skills/site-builder/references/intake.md` | The five questions, the defaults, how to write copy that isn't filler. |
| `.claude/skills/site-builder/references/assembly.md` | Build order, token reference, and the pre-flight checks. |
| `templates/base.html` | The shell: design tokens, header, footer, mobile nav, scroll reveals. |
| `templates/themes.css` | Six palettes — one per kind of business. |
| `templates/sections/` | Eleven sections, each carrying its own markup and its own CSS. |
| `sites/` | Finished sites. One folder each. |
| `index.html` | Gallery page listing what's been built. |

## How the output is built

Think of it like framing a house from a stock plan. `base.html` is the
foundation and the shell — same every time. `themes.css` is the finish
package: paint, trim, fixtures. `sections/` are the rooms; you frame the ones
this owner actually needs and skip the rest.

Three decisions hold the whole thing together:

**One file per site.** Everything — HTML, CSS, JavaScript — lands in a single
`index.html`. No npm, no build step, nothing to install. Drag it onto Netlify
or commit it to GitHub Pages and it's live. More to the point: the owner can
open it in any editor and change a price without calling a developer. That is
the difference between a site they keep and a site that goes stale in four
months.

**Themes are just CSS custom properties.** Every theme defines the same token
names — `--brand`, `--bg`, `--text`, `--radius`, `--font-display`. Sections
never reference a colour directly, so swapping a coffee shop's palette for a
contractor's is one paste, not a rewrite. Add a seventh theme and all eleven
sections inherit it for free.

**Each section owns its own CSS.** `menu.html` carries its markup *and* the
`.menu__*` rules that style it. That means a site only ships the CSS it
actually uses, and adding a section to the library never risks breaking an
existing one. The trade is a little duplication across section files, which
is the right trade — dead CSS in every generated site costs more than a
repeated selector in the library.

## The rules the skill won't break

- No invented reviews, ratings, years-in-business, awards, or licence
  numbers. Those are claims a real business is accountable for.
- No hotlinked stock photos. Gradient fallbacks until the owner supplies real
  files.
- No invented contact details. A wrong phone number is worse than an obvious
  `TODO`.
- No CDN scripts, no web fonts, no analytics unless asked.

## Adding to the library

**A theme** — copy any `:root` block in `templates/themes.css`, change the
values, keep every token name, add the comment line saying which businesses
it suits.

**A section** — copy the nearest section file. Keep the shape: a
`<!-- SECTION: -->` header saying what it's for, a `<!-- STYLE -->` block, a
`<!-- MARKUP -->` block. Use the layout primitives from `base.html` (`.wrap`,
`.section`, `.card`, `.btn`, `.grid--3`) and add only what's genuinely new.
Then add it to the table in `SKILL.md` so the skill knows when to reach for
it.

## Using it

Start a new chat and say what you want to build (*"a site for my coffee
shop"*), and the skill takes it from there.
