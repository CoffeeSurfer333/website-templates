# Assembly

## Build order

1. `mkdir -p sites/<slug>` and copy `templates/base.html` to
   `sites/<slug>/index.html`.
2. **Theme.** Open `templates/themes.css`, copy the chosen `:root { ... }`
   block (comment header included, so the next person knows which it is) and
   paste it over `{{THEME_TOKENS}}`. Set `{{THEME_COLOR}}` to that block's
   `--brand` hex.
3. **Sections.** For each section, in the order from the SKILL.md table:
   - copy everything between `<!-- STYLE -->` and `<!-- /STYLE -->` and
     append it at `{{SECTION_STYLES}}`
   - copy everything between `<!-- MARKUP -->` and `<!-- /MARKUP -->` and
     append it at `{{SECTIONS}}`
   - drop the `<!-- SECTION: ... -->` header comment; keep the inline
     `<!-- repeat: ... -->` hints only where they still help the owner
4. **Repeat the repeatables.** Duplicate `.menu__item`, `.card.service`,
   `.gallery__item`, `<details>` etc. to match the real content, then delete
   the `<!-- repeat -->` comment.
5. **Alternate the backgrounds.** Sections carry `section--alt` as shipped;
   after assembly, walk the page top to bottom and make sure no two adjacent
   sections share a background. Add or remove `section--alt` to fix.
6. **Tokens.** Replace every `{{TOKEN}}` with real content.
7. **Nav.** `{{NAV_LINKS}}` is `<li><a href="#id">Label</a></li>` for each
   section you actually included, in page order. 3–5 links; more is noise.
8. **Schema.** Fill `{{SCHEMA_JSONLD}}` with a `LocalBusiness` object — name,
   address, telephone, url, openingHours. Delete the whole `<script
   type="application/ld+json">` block if you had to guess the address.
9. **Gallery.** Add `sites/<slug>/index.html` to the card grid in the root
   `index.html`.

## Global tokens

These appear in `base.html` and in several sections — set them once and
replace everywhere.

| Token | Example |
|---|---|
| `{{BUSINESS_NAME}}` | Robert's Coffee Cafe |
| `{{SITE_TITLE}}` | Robert's Coffee Cafe — Small-Batch Espresso in Portland |
| `{{META_DESCRIPTION}}` | 150 chars, reads like a sentence, names the town |
| `{{FAVICON_EMOJI}}` | a single emoji, no variation selector |
| `{{THEME_COLOR}}` | the theme's `--brand` hex |
| `{{PHONE}}` / `{{PHONE_RAW}}` | `(503) 555-0142` / `+15035550142` |
| `{{EMAIL}}` | hello@example.com |
| `{{ADDRESS}}` | 412 SE Morrison St, Portland, OR 97214 |
| `{{MAP_URL}}` | Google Maps share link |
| `{{MAP_EMBED_URL}}` | the `src` from Maps → Share → Embed a map |
| `{{HOURS_SUMMARY}}` | Open daily 6am–3pm |
| `{{SOCIAL_LINKS}}` | `<li><a href="...">Instagram</a></li>` per network |

`{{PHONE_RAW}}` must be E.164 (`+` and digits only) or the tap-to-call links
fail silently on mobile.

## Images

Real files go in `sites/<slug>/img/`, referenced relatively
(`img/storefront.jpg`). Until they exist:

- **hero** — delete the `style="--hero-image: url('{{HERO_IMAGE}}')"`
  attribute. The gradient fallback is already in the CSS and looks
  deliberate.
- **about** — delete the `<img>`; the `.about__media` gradient stands alone.
- **gallery** — drop the whole section. A gallery of grey boxes reads as
  broken; no gallery reads as fine.

## Check before you show it

```sh
# 1. No unreplaced tokens. Must print 0.
grep -c '{{' sites/<slug>/index.html

# 2. No leftover assembly scaffolding. Must print nothing.
grep -n 'STYLE -->\|MARKUP -->\|repeat:\|SECTION:' sites/<slug>/index.html

# 3. Tags balance. Both numbers must match.
grep -o '<section' sites/<slug>/index.html | wc -l
grep -o '</section>' sites/<slug>/index.html | wc -l

# 4. Nothing loads from outside the file.
grep -n 'http://\|https://' sites/<slug>/index.html
#    Only allowed hits: the map iframe, the map link, social links, schema.
```

Then read it yourself:

- Every `href="#..."` points at an `id` that exists on the page.
- Every `<img>` has alt text that describes the picture, not the file.
- Headings step down — one `h1`, then `h2`s, no skipped levels.
- The mobile nav opens, closes on a link tap, and `aria-expanded` flips.
- At 360px wide nothing scrolls sideways and no text is under 15px.
- Buttons say verbs.
- Read the copy out loud. If a sentence would be true of any competitor in
  town, rewrite it or cut it.
