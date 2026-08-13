# Prompt 14 — Final polish

---

Final polish pass — four items:

1. REDRAW ALL BEES AS FLAT SVG. Current bees are semi-realistic raster-style
   sprites that clash with the site's flat geometric illustration language.
   Redraw as flat vector bees matching the logo style: rounded oval body in
   #FED406 with bold black stripes, small round head, two simple translucent
   white wings (flutter via quick scale/rotate), tiny stinger. ~24px. Same
   silhouette everywhere (hero, who-we-are, niche, contact). Test legibility
   on both #050505 and yellow backgrounds.

2. IMPLEMENT THE WHO-WE-ARE HEADING SCALE (it's missing). The heading block
   starts at ~1.6x scale while the papers are on screen and scrub-shrinks to
   final size, completing exactly when the last paper exits. transform:
   scale, transform-origin center top, clamp against overflow.

3. MOVE THE CONTACT BEE. Instead of sitting inside the Send message button,
   the bee lands perched on the button's top-right corner (straddling the
   border), resting with a tiny idle bob. It must not overlap the label or
   look like a defect on the CTA.

4. TIGHTEN THE JOURNEY→NICHE GAP. There's ~1 viewport of empty skyline
   after the truck exits. Cut that scroll distance roughly in half, and
   make the handoff explicit: as the truck leaves screen-right, one bee
   enters on a curved path near where the truck exited and flies down
   toward the niche section, clearly visible (not faded), leading the eye
   into the bee-trail section.

---

**Result:** the finished page.

Item 2 is the interesting one. The heading scale *was* built in Prompt 11 and it
did run — but its scroll range started while the section was still rising into
view, so most of the shrink played off-screen and it looked like nothing had been
done. Worth checking on yours: does the oversized heading appear *while you can
see the papers*?
