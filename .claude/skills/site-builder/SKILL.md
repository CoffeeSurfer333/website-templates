---
name: site-builder
description: Build a complete, ready-to-publish website for a small business from a one-line request. Use whenever someone asks for a site, web page, or landing page for a business — "a site for my coffee shop", "I need a website for my roofing company", "build a page for the salon" — or asks to restyle, extend, or add a section to a site already in sites/. Handles the intake questions, picks a theme, assembles the page from templates/, and writes it to sites/<slug>/index.html.
---

# Site builder

Turns "a site for my coffee shop" into a finished single-file website. The
owner should never see a template token, a lorem ipsum, or a broken image.

Output is one self-contained `index.html` — no build step, no npm, no
framework. It opens by double-clicking and deploys to GitHub Pages, Netlify,
or a hosting cPanel by dragging one file. That constraint is deliberate: the
person who owns this site has to be able to change a price without calling a
developer.

## Step 1 — Read the ask before asking anything

From one line you already know most of what you need. "A site for my coffee
shop" gives you the business type, which gives you the theme, the section
list, and the tone. Work those out first, then ask only what you genuinely
can't infer.

Never open with a wall of questions. That is how these projects die.

## Step 2 — One round of questions

Ask **once**, batched, five questions maximum, each with a default already
filled in so the answer can be "yes, all of that". See
`references/intake.md` for the exact question set and how to handle
"you pick".

If the person gives you nothing but the one line, build it anyway with
placeholder contact details clearly flagged in a `TODO` list at the end.
A site they can see beats a questionnaire they abandon.

## Step 3 — Choose the theme and sections

Themes live in `templates/themes.css`. Sections live in
`templates/sections/`. Pick by business type:

| Business | Theme | Sections (in order) |
|---|---|---|
| Coffee, bakery, restaurant, bar | `warm-roast` | hero, highlights, menu, about, gallery, hours-location, testimonials, cta-band |
| Contractor, roofing, HVAC, auto, landscaping | `steel-trade` | hero, highlights, services, gallery, about, testimonials, faq, contact, cta-band |
| Grocer, florist, yoga, wellness, pets | `fresh-market` | hero, highlights, services, about, gallery, hours-location, contact |
| Dental, medical, legal, accounting, IT | `clean-clinic` | hero, highlights, services, about, testimonials, faq, contact |
| Photography, design, salon, barber, boutique | `studio-mono` | hero, gallery, services, about, testimonials, contact |
| Bar, club, venue, gym, food truck | `night-venue` | hero, highlights, gallery, about, hours-location, cta-band |

Not on the list? Pick the row whose *customer* looks most like theirs — a
welding shop sells like a contractor, a wine bar like a restaurant.

Adjust freely: drop `gallery` when there are no real photos, drop
`testimonials` when there are no real reviews, add `faq` whenever the owner
mentions the same question coming up on the phone. Eight sections is a full
site; six is a good one; four is thin.

## Step 4 — Assemble

Follow `references/assembly.md`. Short version: copy `templates/base.html`,
paste the theme block into `{{THEME_TOKENS}}`, paste each section's STYLE
into `{{SECTION_STYLES}}` and its MARKUP into `{{SECTIONS}}`, then replace
every `{{TOKEN}}` with real content.

Write to `sites/<slug>/index.html` where `<slug>` is the business name in
kebab-case. Add the site to the gallery in the root `index.html`.

## Step 5 — Check before you show it

Run every line of the checklist in `references/assembly.md`. The one that
matters most: **`grep -c '{{' sites/<slug>/index.html` must return 0.**
A shipped `{{PHONE}}` is the difference between a real site and a demo.

## Step 6 — Hand it over

Tell them where the file is, what you assumed, and what still needs their
input — real photos, the Formspree endpoint, the exact hours. Keep it to a
short list they can act on. Then offer the next move: publish it, change the
colours, or add a page.

## Rules that don't bend

- **Never invent a review, a rating, a years-in-business figure, an award, a
  certification, or a licence number.** These are claims a real business is
  accountable for. No source, no claim — leave the section out.
- **Never hotlink stock photos.** No `unsplash.com` URLs, no external image
  hosts. Use the CSS gradient fallbacks until the owner supplies real files,
  and list "add photos to `sites/<slug>/img/`" in the TODOs.
- **Never invent contact details.** A wrong phone number is worse than an
  obvious placeholder. If you don't have it, write `TODO: phone` and say so.
- **No external dependencies.** No CDN scripts, no web fonts, no icon fonts,
  no analytics unless asked. The font stacks are system fonts on purpose.
- **Every image needs real alt text** and every form field a real `<label>`.
