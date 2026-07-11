# Week 2 Report — Implementation of Responsive Web Design
**Project:** Kettle &amp; Bean — Specialty Coffee Roasters (demo brand)
**Author:** Himanshu Jain
**Stack:** HTML5, CSS3 (no frameworks), vanilla JavaScript for the nav toggle only

> The task asked me to build a website "from scratch" without specifying a
> subject, so I invented a fictional coffee-roastery brand to design for. A
> product/retail-style site gave me a real reason to use fluid image
> galleries, product cards, and a contact form — more surface area for
> responsive techniques than a text-only page would.

---

## 1. What I built

A single-page site for a fictional specialty coffee roaster: sticky
header/nav, hero, story/about, menu (product grid), photo gallery, a
visit/contact section with a signup form, and a footer. The brief specifically
named three techniques to demonstrate — **media queries, flexible grids, and
fluid images** — so I made sure each one shows up clearly and is explained
below, rather than blurring them together.

## 2. Design decisions

**Concept:** the subject is a coffee roaster, so I leaned on the vernacular of
actual coffee packaging — kraft-paper labels, rubber-stamped text, hanging
tasting tags with lot numbers and origin details — instead of a generic
"business landing page" look. The signature element is a **hanging tasting
tag** in the hero, styled like the swing-tags roasters staple onto bean bags
(lot number, origin, tasting notes, roast level), overlapping the hero image.

**Color palette:**
| Token | Hex | Use |
|---|---|---|
| `--bg` | `#1E2A1C` | Page background (dusk green, not black or cream) |
| `--bg-2` | `#24331F` | Card surfaces on the dark background |
| `--paper` | `#F6EFDD` | Kraft-paper surfaces — tags, the contact form, footer text |
| `--ink` | `#2B2118` | Text on paper surfaces |
| `--ochre` | `#C68A28` | Roasted-gold accent — CTAs, prices, highlights |
| `--wine` | `#7A2E3B` | Deep wine — used sparingly for contrast accents |

I deliberately avoided the cream-background-plus-terracotta-accent look that's
become a default "safe" choice for this kind of brief — a dark, dusky green
ground with kraft-paper elements floating on top reads more like the actual
material world of a roastery (dark roasted beans, brown-paper packaging)
without falling back on a template palette.

**Typography:** **Piazzolla** (serif, used italic for the wordmark and origin
names) for display text, and **Karla** (grotesque sans) for body copy, labels,
and UI — two families only, each doing one job.

## 3. The three responsive techniques, explained separately

The task named these as distinct skills, so here's how each one is actually
used in the code — not just "it's responsive," but which technique does what.

### a) Flexible / fluid grids
The **menu** and **gallery** sections use
`grid-template-columns: repeat(auto-fit, minmax(260px, 1fr))`. This is a
*fluid* grid: the number of columns is never set by a media query — the grid
itself decides how many `260px`-minimum columns fit the available width and
stretches them to fill the rest. Shrink the window a little and a menu card
just gets narrower; shrink it past `260px` and a column drops out on its own.
Media queries are only used later to override this for very small screens
(see 480px breakpoint below), not to control the base behavior.

### b) Fluid images (three different levels, on purpose)
I used three different image techniques, from simplest to most advanced,
in three different places, and picked deliberately for each:

1. **Story section — basic fluid image.** `img { width: 100%; height: auto; }`
   The image just scales with its container. Simplest technique, appropriate
   for a single illustrative image with no cropping needs.
2. **Gallery — `object-fit: cover` + `aspect-ratio`.** Each gallery figure is
   locked to a `1/1` (or `2/1` for the two wider frames) aspect ratio via
   CSS, and the image inside uses `object-fit: cover` to fill that box
   without distorting, cropping in in whatever way keeps the image centered.
   This is the technique real photo galleries use, since source images
   rarely arrive in the exact ratio a grid needs.
3. **Hero — `<picture>` with art direction.** The hero doesn't just resize
   one image — it swaps to a *different crop entirely* depending on viewport
   width: `<source media="(min-width: 700px)" srcset="hero-wide.svg">` for
   desktop, falling back to a portrait-oriented crop (`hero-tall.svg`) on
   phones. This is "art direction," the most advanced responsive-image
   technique, used because a wide landscape composition looks cramped and
   badly cropped on a narrow phone screen — a different composition works
   better than the same one scaled down.

### c) Media queries
Three breakpoints, chosen from where the content itself started to break, not
from named devices:
- **960px** — two-column sections (hero, story, visit) stop having enough
  room per column and collapse to one stacked column.
- **760px** — the nav links no longer fit next to the wordmark, so the
  hamburger menu takes over (JS toggles a `.open` class, animated via
  `max-height` in CSS).
- **480px** — fine-tuning for small phones: the tasting tag shrinks so it
  doesn't overflow its image, and the gallery drops to a fixed 2-column grid
  since `auto-fit` alone was leaving single-column gaps too tall to scroll
  through comfortably at that width.

### Bonus: a container query
The menu cards use `container-type: inline-size` with
`@container (max-width: 300px) { .menu-card { flex-direction: column; } }`.
Unlike a media query, this responds to the *card's own width*, not the
viewport's. Right now the fluid grid never actually squeezes a card under
300px, so this rule is dormant today — but if the grid is ever changed to
3 or 4 columns, the cards will automatically restack without anyone having to
go back and add a new media query for it. I included it as a demonstration of
a genuinely modern CSS feature, with a note in the code explaining why it's
there.

## 4. Challenges and how I solved them

1. **`<picture>` breakpoint not matching the CSS breakpoint.** I initially
   set the `<picture>` art-direction swap at `600px` and the main layout
   breakpoint at `760px`. In the 600–760px range the hero image would switch
   to the "wide" crop while the layout was still stacked (mobile) width,
   which looked cramped. I moved the `<picture>` breakpoint to `700px` so the
   image and layout change together more sensibly.

2. **Fluid grid leaving awkward single-column gaps on the gallery.**
   `auto-fit, minmax(240px, 1fr)` looks great on desktop and tablet, but on a
   360px-wide phone it collapses to one column with very tall square images,
   which meant a lot of scrolling for not much content. I overrode it with a
   fixed `1fr 1fr` at the 480px breakpoint specifically for the gallery — a
   case where "fluid" and "readable" pulled in different directions and a
   breakpoint was the right tool.

3. **`object-fit: cover` needing an explicit box to crop into.** My first
   attempt at the gallery just set `object-fit: cover` on images with no
   `aspect-ratio` on the parent, and images collapsed to zero height because
   there was nothing for them to "cover." Adding `aspect-ratio: 1 / 1` (and
   `2 / 1` for the wide frames) on the `.g-item` figure gave `object-fit`
   an actual box to fill.

## 5. Testing

Checked in browser dev tools' device toolbar at roughly 1440px (desktop),
1024px and 820px (tablet, portrait and landscape), 430px and 375px (phone).
Also manually resized the browser window slowly across the full range to
catch any layout "jump" or overlap between the fixed breakpoints, which is
how the 600px/760px `<picture>` mismatch in Challenge 1 was actually found.

## 6. Accessibility notes

- Semantic tags throughout (`<header>`, `<nav>`, `<main>`, `<section>`,
  `<article>`, `<figure>`/`<figcaption>`, `<form>`, `<footer>`).
- All gallery and hero images have descriptive `alt` text; menu icons are
  marked `aria-hidden="true"` since they're decorative and their content
  (drink name, price, notes) is already in adjacent text.
- Form inputs have associated `<label>` elements and `autocomplete` hints.
- Skip-to-content link for keyboard users.
- `:focus-visible` outlines on every interactive element.
- `prefers-reduced-motion` respected — smooth scrolling and hover transforms
  are disabled for users who request reduced motion.

## 7. Files delivered

- `index.html` — semantic HTML structure
- `style.css` — all styling: tokens, fluid grids, fluid images, media
  queries, and the container query
- `images/` — 9 original SVG illustrations (hero art-direction pair, story
  image, 6 gallery images)
- `report.md` — this report
