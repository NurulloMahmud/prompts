# Prompt 04 — Redesign as a scroll-driven story

> The big one. Everything after this is refinement. Expect it to take a while.

---

Redesign this landing page (Nahl Group — software agency for US trucking &
logistics companies) into a scroll-driven storytelling page, in the style of
award-winning freight sites: pinned sections, scroll-scrubbed SVG animations,
smooth scrolling, and cinematic section transitions.

CRITICAL CONSTRAINTS — do these first:
- Read the existing page before writing anything. Keep the contact form markup
  and fields exactly as they are, and keep all SEO: title, meta description,
  Open Graph tags and JSON-LD must stay untouched.
- This is a redesign, not a rewrite. Reuse the existing structure. No frontend
  framework — vanilla JS + GSAP is fine.
- Brand: yellow #FED406, black #050505, white #FCFCFC. Bold, confident,
  industrial. Typography: heavy grotesk headlines (Archivo Black + Inter via
  Google Fonts), oversized hero type.

TECH STACK for the animation layer:
- GSAP 3 + ScrollTrigger, and Lenis for smooth scrolling
- All illustrations as inline SVG, flat geometric style, using only brand
  colors + a few neutral grays — no stock images, no emoji icons (replace the
  emoji service icons with custom inline SVG icons)
- Respect prefers-reduced-motion: disable scrub/pin, fall back to simple fades
- Mobile: replace pinned scrub sections with lightweight fade/slide-in reveals;
  the page must stay fast on phones
- Keep total JS under ~150KB excluding GSAP

NARRATIVE — the page tells the story of "a load's journey through software."
Instead of a physical shipment, we animate how Nahl Group's automation carries
a load from booking to payment. Sections in order:

1. HERO (pinned, dark #050505): Oversized headline "We automate the busywork
   that slows your business down" with staggered line-by-line reveal. Behind
   it, a subtle animated network of route lines and nodes (SVG paths that draw
   themselves in) suggesting a US freight map. Yellow accent glows. Existing
   CTAs: "Start a conversation" → #contact, "See our work" → projects.nahl.uz.

2. THE PROBLEM (scroll-scrubbed): A flat SVG scene of a cluttered desk /
   spreadsheet chaos — papers, windows, red error marks — that as you scroll
   gets swept away / collapses, replaced by a single clean yellow dashboard
   card. Copy from the current "Who we are" section fades in alongside.

3. THE JOURNEY (the centerpiece — pinned, long scrub): A side-view
   flat-illustration timeline where a yellow semi-truck drives left-to-right
   as the user scrolls. Along the road, it passes stations that each represent
   a service (these replace the current services grid):
   - Load board / dispatch (crane loads a container labeled "LOAD" onto the truck)
   - API integrations (data lines plug into the truck from TMS/ELD/accounting nodes)
   - AI & LLM features (a document flies in and gets stamped/sorted)
   - Data pipelines (the road itself becomes a flowing pipeline under the truck)
   - Settlements (a dollar/invoice token pops out at delivery)
   Wheels rotate proportionally to scroll. Each station's title + 2-line
   description pins briefly as the truck passes.

4. NICHE SECTION (curved transition): A large yellow curved shape sweeps in
   (like a road curve) transitioning to a light section. "Specialists in
   trucking & logistics" with the existing bullet list, each bullet revealed
   with a stagger and a small animated SVG icon.

5. FOUNDERS: Keep the existing founder cards and photos, but reveal them with
   a scroll-triggered clip-path + parallax effect. Keep the Instagram links.

6. PROJECTS CTA: Full-width band, marquee-style scrolling text
   "See what we've shipped →" linking to projects.nahl.uz.

7. CONTACT: Keep the form exactly as-is (same fields, action, honeypot),
   restyled to match: dark section, yellow submit button, subtle focus
   animations.

FOOTER: keep current links/structure, restyled.

POLISH CHECKLIST before you're done:
- Custom easing (power3/expo), nothing linear
- A thin yellow scroll-progress bar fixed at top
- Nav: keep the anchor links; add background blur + shrink on scroll
- No layout shift, and the page must stay fast on mobile
- Keep all existing SEO: title, meta, OG tags, JSON-LD untouched

Work iteratively: first build section 3 (the truck journey) alone in an
isolated test page so we can tune the animation feel, show me, then integrate
the rest.

---

**Result:** the truck-journey section, built standalone in a test page for
review. Don't integrate yet — the next several prompts tune it.
