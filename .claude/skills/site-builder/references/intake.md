# Intake

## The one round of questions

Ask these together, once, with your guesses already filled in. Every answer
should be optional — "sounds good" is a complete reply.

1. **Name and location.** "I've got *Robert's Coffee Cafe* — what's the
   street address you want on the site?"
2. **The one thing you're best at.** One sentence. This becomes the
   headline. If they ramble, take the most specific noun in what they said.
3. **How customers reach you.** Phone, email, or a booking link — whichever
   actually gets answered.
4. **Hours** (walk-in businesses) or **service area** (trades and mobile
   businesses). Not both.
5. **What should happen when someone likes the site?** Call, book, order,
   visit, quote. This sets every button on the page.

Things you do **not** ask about: colours, fonts, layout, "modern vs classic",
how many pages. You choose those; they react to something real. Asking a
business owner to design is how you get a site nobody ships.

## When they say "you pick"

Build with these defaults and flag them:

| Unknown | Default | Flag as |
|---|---|---|
| Phone | `TODO: phone` | Needs your real number |
| Email | `hello@<slug>.com` | Placeholder — change or remove |
| Address | Their city only | Needs street address |
| Hours | Mon–Fri 8–5, Sat 9–2, Sun closed | Guessed — confirm |
| Photos | Gradient fallbacks | Drop real photos in `img/` |
| Form endpoint | `#` with the form left in | Wire up Formspree (2 minutes) |

## Writing the copy

The owner is not going to write this. You are. Rules that make local-business
copy work:

- **Headline = what you sell + who you sell it to + where.** "Small-batch
  espresso, roasted two blocks from your desk" beats "Welcome to our cafe".
- **Say the specific thing.** "Same-day roof leak repair" beats "quality
  workmanship". Specifics are believable; adjectives aren't.
- **Second person.** "Your morning" not "our customers".
- **Numbers when you have them, silence when you don't.** Never manufacture
  "over 500 happy customers" — see the rules in SKILL.md.
- **Cut every sentence that would be true of a competitor.** "Family owned
  since 1987" is theirs. "We're passionate about quality" is nobody's.
- Body copy: 2–3 sentences per block. Nobody reads paragraph four.

## Naming the buttons

The primary button is a verb the customer would say out loud: *Order ahead*,
*Get a free quote*, *Book a table*, *Call the shop*. Never *Learn more*,
never *Submit*, never *Click here*.

Keep the header CTA and the hero CTA the same action so the page has one
obvious next step.
