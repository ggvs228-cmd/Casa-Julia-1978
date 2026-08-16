---
name: website-builder
description: Builds a single-file, fast, genuinely good-looking website for a small business — restaurants, bars, and local shops in Barcelona in particular. Researches the business first, picks a deliberately different design direction every build, and never repeats a layout. Use whenever the user pastes a Google Maps URL, a business website, or a business description and wants a site, a landing page, or a client demo. Triggers on "build me a website", "make a site for [business]", "build a demo for this prospect", or any business URL paired with site-building intent.
version: 5.0
---

# Website Builder

One HTML file. Fast on a phone. Looks like someone who cared made it.

**Three tests, all must pass:**
1. **It works on a phone before it works anywhere else.** Mobile is not a breakpoint, it is the product.
2. The owner sees *his* restaurant, not a website.
3. Put it next to the last site you built. If a stranger would guess the same person made both, you failed. Different businesses get different designs, not the same design with different photos.

Test 3 is the hard one — Step 2 exists to force it. Test 1 is the one that decides whether the site is useful at all.

---

## Mobile is the product, not a breakpoint

Around 85% of people looking up a restaurant are on a phone, standing outside, deciding where to eat in the next four minutes. The owner will also open your demo on his own phone, in his own doorway, on 4G. If it's slow or fiddly there, nothing else in this document matters.

**Design at 380px wide first. Only widen once the phone view is finished.** Never design a desktop layout and shrink it.

**Hard requirements:**

- `<meta name="viewport" content="width=device-width, initial-scale=1">` — first thing in `<head>`
- **Zero horizontal scroll at 320px.** Test it. One overflowing element ruins the whole page.
- Tap targets minimum **44×44px**, with at least 8px between them. Thumbs, not cursors.
- **Nothing important behind a hover.** Hover doesn't exist on a phone. If a caption, price, or link only appears on hover, it's invisible to most visitors.
- Body text **16px minimum** — below that, iOS zooms the page on input focus and the layout jumps.
- Phone number is a **`tel:` link, always tappable**, and reachable in the bottom third of the screen where the thumb sits. A fixed call button is usually right; keep it small and don't cover content.
- Menu readable **without pinch-zoom.** A PDF menu is a failure. So is a wide table. Stack menu items vertically on mobile.
- Hero must fit **one screen at 380×670** without the name being cut off. Use `svh` not `vh` — `100vh` breaks under mobile browser chrome.
- Images sized for phones: never ship a 1920px hero to a 380px screen. Use `srcset` or cap at `?w=900&q=80` for mobile.
- **Under 100 KB of code, under 1.5s to first paint on 4G.** No web font over 2 files. No JS library.
- Address opens the map app; WhatsApp opens WhatsApp. One tap, no copy-paste.
- Test with one thumb, one hand. If you'd need two hands, redesign it.

**Archetypes that need a mobile plan up front:** split screen (stack it, don't shrink it), horizontal spine (must be swipeable with visible overflow cues), offset grid (collapses to a single column — make sure it still has personality when it does), full-viewport sections (use `svh`, and never trap the scroll).

---

## Scrolling must feel instant

If scrolling feels heavy, floaty, or delayed, the site feels cheap no matter how good it looks. **Native scroll is already smooth. The job is to not break it.**

### Never hijack the scroll

No Lenis, no Locomotive, no smooth-scroll library, ever. They intercept the scroll event and re-render position on a lerp, which is *by definition* a delay between the finger moving and the page moving. On a phone it feels broken. This is the single most common cause of the lag.

`scroll-behavior: smooth` is fine — it only affects anchor jumps, not finger scrolling — but scope it and respect the user:

```css
@media (prefers-reduced-motion: no-preference) {
  html { scroll-behavior: smooth; }
}
```

### The six things that actually cause scroll lag

1. **Non-passive scroll listeners.** Every listener must be passive, or the browser waits to see whether you'll cancel the scroll:
   ```js
   window.addEventListener('scroll', fn, { passive: true });
   ```
   Better: don't listen to scroll at all. Use `IntersectionObserver` for reveals and `position: sticky` for headers — both run off the main thread.

2. **`backdrop-filter: blur()` on a sticky header.** Very expensive on mobile GPUs, repainted every frame while scrolling. This is the second most common cause. Use a solid or 92%-opaque background instead.

3. **`background-attachment: fixed`.** Janky everywhere, effectively broken on iOS. Never use it. For a parallax feel, use a `transform: translate3d()` on a `position: sticky` element instead — or skip parallax entirely.

4. **Animating the wrong properties.** Only `transform` and `opacity` are composited. Animating `top`, `left`, `height`, `width`, `margin`, or `box-shadow` forces layout on every frame:
   ```css
   /* no  */ .reveal { top: 20px; transition: top .4s; }
   /* yes */ .reveal { transform: translateY(20px); transition: transform .4s, opacity .4s; }
   ```

5. **Images without dimensions.** Every image needs explicit `width` and `height` (or `aspect-ratio`), or the page reflows mid-scroll and jumps under the thumb. Add `decoding="async"` too.

6. **Too much off-screen work.** Let the browser skip what isn't visible:
   ```css
   section { content-visibility: auto; contain-intrinsic-size: auto 600px; }
   ```

### The reveal pattern — the only scroll JS on the page

```js
const io = new IntersectionObserver((entries) => {
  for (const e of entries) {
    if (e.isIntersecting) {
      e.target.classList.add('in');
      io.unobserve(e.target);           // stop watching once fired
    }
  }
}, { rootMargin: '0px 0px -10% 0px' });

document.querySelectorAll('[data-reveal]').forEach(el => io.observe(el));
```

```css
[data-reveal] { opacity: 0; transform: translateY(16px); }
[data-reveal].in { opacity: 1; transform: none; transition: opacity .5s ease, transform .5s ease; }
@media (prefers-reduced-motion: reduce) {
  [data-reveal] { opacity: 1; transform: none; transition: none; }
}
```

`unobserve` after firing matters — leaving 40 elements observed for the whole session is wasted work on every frame.

### Also

- `overscroll-behavior-y: contain` on horizontal carousels, so a sideways swipe doesn't fight the page scroll
- Sticky headers: `position: sticky` in CSS. Never a scroll listener toggling a class
- Don't animate more than a handful of elements at once. Staggering 30 cards is what makes mid-page scroll stutter
- No `will-change` sprinkled around — it allocates GPU memory permanently. Use it on one element at most, or not at all

### Verify before shipping

Open Chrome DevTools → Performance → record while scrolling on mobile emulation with 4× CPU throttle. Look for frames over 16ms. If the flame chart shows *Recalculate Style* or *Layout* during scroll, something on the list above is the culprit.

---

## Step 0 — Read the build log first

Before anything else, open `~/sites/BUILD-LOG.md` (create it if missing).

It records every site built: business, layout archetype, type pairing, hero form, palette anchor, signature element.

**You may not reuse any layout archetype, type pairing, or hero form from the last 3 builds.** Not "try to vary it" — you may not. If the natural choice is taken, take the second-best one. Constraint is what produces range; left free, you will pick the same thing every time.

---

## Step 1 — Research the business properly

This decides whether the demo lands. Everything else is execution.

Fetch the Maps listing / site / Instagram: name, type, address, phone, hours, price range, rating, review count, existing website.

Then **read 20–30 reviews and find the specifics** a generic site could never contain:

- **The dish people name.** Reviews don't say "great food", they say the *croquetas*, the *arroz*, the *tortilla*. That dish belongs on the page.
- **The person.** The owner, the chef, the waiter everyone describes. A real person beats any animation.
- **The age or origin.** "Casa Julia 1978", "tres generaciones", "desde 1963". If a date exists, it can carry the whole site.
- **The phrase that repeats.** Eight reviews saying "como en casa" or "de toda la vida" is brand voice already written by the customers.
- **What they're known for.** Menú del día, terrace, late kitchen, halal, vermut hour.
- **The friction.** Complaints about wrong hours, no menu online, unreachable phone — each is a section on the site and a line in the pitch.

If the facts are thin, ask for one thing (menu photo, interior shots). **Never invent testimonials, quotes, awards, certifications, years in business, or prices.** The owner reads the testimonials first, and a fabricated quote from a customer he doesn't recognise ends the sale in ten seconds.

---

## Step 2 — Choose the design direction (before writing any code)

Pick one option from each axis. Write the choices down. Then build exactly that.

### A. Layout archetype — pick 1 (not used in last 3 builds)

1. **Full-bleed photo** — edge-to-edge image, content in one narrow centred column below
2. **Split screen** — type on one half, photo on the other, hard vertical division, no overlap
3. **Editorial** — large headline over a text grid, photography enters below the fold
4. **Menu-first** — the menu *is* the landing page, hero reduced to a thin band
5. **Single screen poster** — everything above the fold, scrolling only reveals detail
6. **Horizontal spine** — a sideways-scrolling gallery or menu as the page's backbone
7. **Offset grid** — deliberately misaligned blocks, generous asymmetric whitespace
8. **Full-viewport sections** — scroll-snapped panels, one idea per screen

### B. Type pairing — pick 1 (not used in last 3 builds)

1. High-contrast serif display + neutral grotesque body
2. Condensed sans in caps + humanist body — signage, market stall
3. Slab serif + plain sans — sturdy, old shop
4. Geometric sans display + serif body — the inversion, feels modern
5. Rounded sans throughout, one weight jump — casual, warm
6. Monospace for labels and prices + serif body — contemporary, deliberate
7. One handwritten face used exactly once + clean sans for everything else

Two fonts maximum. Load only the weights actually used.

### C. Palette — anchor it to a real object

Do not pick colours from taste. Pick them from something physically in that restaurant: the floor tiles, the awning, the sign, the wine, the ceramic, the tablecloth, the neon, the wood. Name it in the log. Four to five values as CSS variables.

**Never twice in a row:** a warm cream base, a dark navy base, or a near-black base. Rotate the ground.

### D. Hero form — pick 1 (not used in last 3 builds)

1. Full photo, name over it
2. Type only, no photograph, set very large
3. Mosaic of small photos
4. One dish, cropped hard and close
5. The façade with the actual sign
6. The menu itself as the opening image
7. Colour field with a single object cut out

### E. Signature — pick exactly 1, different every build

The one thing this site is remembered by. Everything else stays quiet around it.

Menu set like a printed card · a live open/closed state on the hours · a year timeline (only with real history) · the famous dish name used as background texture · dividers drawn from their own tile pattern · prices set like a market board · photo captions in the owner's voice · the neighbourhood drawn as a small map

### F. Motion budget — pick 1

None · fade-in on scroll only · one orchestrated load sequence · hover-only micro-interactions

Never more than one. Layered animation is the loudest possible tell.

### Banned — these appear regardless of subject

- Cream `#F4F1EA` + serif + terracotta `#D97757`
- Near-black + one acid-green or vermilion accent
- Broadsheet hairline rules with zero border-radius
- Playfair Display + Inter (the single most overused pairing)
- Inter as a display face
- 135° gradient overlay on a hero photo
- Three equal feature cards in a row
- Glassmorphism, purple-to-blue gradients, particle backgrounds
- **A centred hero with a headline and two buttons.** This is your actual repeat offender.

### The swap test

Before coding: could you drop this exact design onto the previous restaurant and have it work fine? If yes, it isn't a design for this business, it's a template. Change the axis that's making it interchangeable — usually the layout archetype.

---

## Step 3 — Structure

Only what the business needs. Most local restaurants need six things, but the *order and prominence* follow the archetype from Step 2 — a menu-first build does not open with a photo hero.

1. **Opening** — real photo or type, business name, one line on what it is and where, call + menu actions
2. **Menu** — the real thing, real prices, grouped. If real prices aren't published anywhere, list the dishes without prices rather than estimate them. The most-visited part of a restaurant site by a wide margin
3. **Story** — two or three paragraphs from Step 1. The dish, the person, the year, the phrase
4. **Photos** — 4 to 6, mostly food, theirs where possible, never stock from a different cuisine
5. **Practical** — hours table, address, map, `tel:` link, WhatsApp, reservation link if they use TheFork or Cover Manager
6. **Footer** — hours, address, phone, social, legal links

Add a section only when the business justifies it. No invented stat counters, no "500+ clientes satisfechos", no testimonial carousel with made-up names.

---

## Step 4 — Build

**One self-contained `index.html`.** CSS in `<style>`, JS in `<script>`. Opens from a phone with no build step.

**Keep it light.** No GSAP, Lenis, AOS, Swiper, tsParticles, VanillaTilt, Splitting.js. Modern CSS covers it: `IntersectionObserver` for reveals (~10 lines), `scroll-behavior: smooth`, `scroll-snap-type` for carousels, CSS for everything hover and sticky.

Lighthouse **mobile** score above 90 — that's the only score that counts. Desktop is a courtesy.

**Non-negotiable:**
- Everything in the mobile section above
- `<title>` and meta description with business name and neighbourhood
- `schema.org` JSON-LD: `Restaurant` / `LocalBusiness` with address, hours, phone, price range
- Open Graph tags — this is what renders when he forwards it in WhatsApp, and he will
- `alt` on every image, explicit `width`/`height`, `loading="lazy"` below the fold
- Visible focus states, semantic HTML, `prefers-reduced-motion` honoured
- WebP where possible; Unsplash gets `?w=1600&q=80` plus a CSS gradient behind it so a 404 isn't a white hole
- `<meta name="robots" content="noindex">` on any demo that goes online

**Barcelona specifics:**
- Spanish primary, Catalan and English available. Never ship English-only to a Horta bar
- *Aviso legal* and privacy/cookie links in the footer, even as stubs — legally required, and most cheap competitors skip it
- € prices, 24h times, phone as `+34 XXX XX XX XX`

---

## Copy rules

- No em-dashes or en-dashes. Commas, colons, or rewrite
- No "eleva tu negocio", "en el mundo actual", "tu socio de confianza", "descubre la experiencia" — in any language
- Never lorem ipsum, never a placeholder that ships
- Concrete beats polished: "Croquetas de jamón hechas cada mañana" over "cocina artesanal de calidad"
- Write how the owner talks, not how an agency writes

---

## Step 5 — Log it

Append to `~/sites/BUILD-LOG.md`:

```
## [Business] — [date]
Archetype: 3 (editorial)
Type: 6 (mono labels + serif body) — Space Mono / Lora
Palette anchor: green-and-white floor tiles — #1F3D2B #F7F4EC #C4442E #2A2622
Hero form: 5 (façade with sign)
Signature: prices set like a market board
Motion: fade-in on scroll only
```

Kept short on purpose. Its only job is to stop the next build repeating this one.

---

## Before handing it over

- [ ] Could the owner tell it's his restaurant from the opening screen alone?
- [ ] At least one detail that only comes from actually reading the reviews?
- [ ] Real menu, real prices, real hours, real phone?
- [ ] Nothing invented — no fake quotes, stats, awards, dates?
- [ ] Archetype, type pairing, and hero form all differ from the last 3 builds?
- [ ] Passes the swap test?

**Mobile gate — check every one at 380px before anything else:**
- [ ] No horizontal scroll at 320px?
- [ ] Menu readable without pinch-zoom?
- [ ] Every tap target 44px or bigger, nothing important hidden behind hover?
- [ ] Phone number tappable and thumb-reachable?
- [ ] Hero fits one screen without the name being cut off (`svh`, not `vh`)?
- [ ] Loads in under 1.5s on 4G, Lighthouse mobile above 90?
- [ ] Scroll feels instant — no smooth-scroll library, all listeners passive, no `backdrop-filter` on the sticky header?
- [ ] Only `transform` and `opacity` animated? All images have width/height?
- [ ] Usable one-handed, one thumb?

- [ ] Correct language, legal links present, `noindex` if it's a live demo?
- [ ] Logged?

---

## Output

```
~/sites/[business-name-kebab]/index.html
```

`mkdir -p`, write, open. Then report in three lines: the file path, the design direction in one sentence, and the single research detail the page is built around. That detail is also your opening line to the owner — he should hear his own restaurant described back to him before he sees the screen.
