# Prompt 11 — The bee motif

---

Three changes to the landing page. Keep the truck journey section exactly as it
is.

1. HERO — BEES DRAW THE LINES. Nahl means "bee" — make the hero lines
   bee flight paths. Replace each static curved line + end dot with:
   a small bee (SVG, ~22-28px: black/yellow striped abdomen, two
   translucent wings with a rapid flutter via scale/rotate keyframes)
   flying along the existing curve path, auto-rotating to face travel
   direction, while the line draws itself behind the bee, linked to the
   same progress. Style the trails as small dashes (classic bee-path
   illustration look) at the current subtle opacity. Where each line ends,
   the bee replaces the current dot: it stays hovering with a gentle
   ±3px bob and occasional micro-drift. Stagger the bees so they don't
   move in sync. Keep it calm — bees are ambient, never distracting from
   the headline. prefers-reduced-motion: static dashed lines, bees
   stationary at line ends, no flutter.

2. BEES FLY INTO "WHO WE ARE". As the user scrolls from hero into the
   who-we-are section, 2-3 of the hero bees leave their paths and fly
   down (scroll-scrubbed) into the paper-chaos scene. Narrative beat: the
   bees are what disperses the paperwork — time their arrival so papers
   begin scattering as the bees sweep through them. After the sweep, the
   bees settle hovering around the WHO WE ARE badge, then fade/fly off as
   the user scrolls deeper.

3. "WHO WE ARE" HEADING SCALE. The section heading ("A software agency
   built around your operations" + WHO WE ARE badge block) starts
   oversized (~1.6-1.8x, clamp so it never overflows) while the papers
   are still on screen, and scrub-shrinks to its current size as the
   papers scatter away — completing exactly when the last paper exits.
   Use transform scale (not font-size) for smoothness, transform-origin
   center top.

---

**Result:** bees become the page's signature. Watch item 3 — it's easy to build
it correctly but hook it to a scroll range that plays before the section is on
screen, which makes it look like nothing happened.
