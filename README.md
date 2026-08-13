# Building a scroll-driven landing page, one prompt at a time

Every prompt behind the [nahl.uz](https://nahl.uz) landing page, in order.

Run them one at a time in [Claude Code](https://claude.com/claude-code), in a
single folder, and you'll end up with the same page: a dark, scroll-driven story
where a semi-truck hauls a load through five software stations, then hands off to
a bee that leads you down the rest of the page.

**Start with Prompt 00** — it builds the page from an empty folder. Everything
after it edits what already exists, so the order matters.

## The sequence

| # | Prompt | What it adds |
|---|--------|--------------|
| [00](prompt-00.md) | Build the landing page | The base site — all sections, SEO, responsive |
| [01](prompt-01.md) | Founder bios | Copy written for business owners |
| [02](prompt-02.md) | Founders, first pass | Bigger photos, clearer text |
| [03](prompt-03.md) | Founders layout + fixes | Side-by-side cards, Instagram icon |
| [04](prompt-04.md) | **Scroll-driven redesign** | The big one — the whole storytelling page |
| [05](prompt-05.md) | Journey mechanics | Load the load, dwell zones, wheels, exit |
| [06](prompt-06.md) | Caption bug | Two real bugs — scroll sync and skipped captions |
| [07](prompt-07.md) | Anticipation | Builds complete *at* alignment, not start there |
| [08](prompt-08.md) | A real semi | Class 8 tractor-trailer |
| [09](prompt-09.md) | Focal band + Cascadia | Nothing cropped; recognisable truck |
| [10](prompt-10.md) | Build the rest | All remaining sections, assembled |
| [11](prompt-11.md) | The bee motif | Hero bees, paper sweep, heading scale |
| [12](prompt-12.md) | Bees carry the page | Niche trail, handoff, bee lands at the form |
| [13](prompt-13.md) | Item explanations | A line of copy under each niche item |
| [14](prompt-14.md) | Final polish | Flat bees, perched CTA bee, tighter handoff |

## What you need

Claude Code and a browser. That's it — the page is plain HTML, CSS and
JavaScript with no build step and no backend. GSAP, ScrollTrigger and Lenis do
the animation; open `index.html` directly to see your progress.

## Three things worth knowing

**These aren't one-shot prompts.** Each one took several rounds of back-and-forth
— rejecting output, catching bugs, re-tuning timings. The prompts are the opening
move of a conversation, not a magic incantation. Prompts 06 and 14 exist purely
because something looked finished and wasn't.

**Scroll animation lies to you.** The two nastiest bugs in this build both looked
fine in a screenshot and were broken in motion: captions that a fast scroll frame
jumped clean over, and a heading animation that ran perfectly but off-screen.
After each prompt, actually scroll the page — slowly, then fast, then with Page
Down. That's the only real test.

**Change the content.** The prompts are written for a specific agency. Swap in
your own name, sector and copy as you go — the structure and the motion are the
transferable part.

## Credit

Built with Claude Code. If you make something with these, I'd love to see it.
