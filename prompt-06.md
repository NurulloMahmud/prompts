# Prompt 06 — Caption bug, station 3, exit

> This one exists because things shipped broken. Worth running even if your
> version looks fine — the underlying causes are easy to reproduce.

---

Two fixes for the journey section:

1. REGRESSION: captions for stations 3, 4, 5 never appear (panels stay at
   opacity 0 with empty text; only stations 1–2 work). Also, caption
   visibility appears to be driven by Lenis wheel/velocity events — drive it
   from the master scrubbed ScrollTrigger timeline instead, so captions fire
   on keyboard scrolling, anchor jumps, and programmatic scroll too. Verify
   by scrolling with Page Down only: all 5 captions must appear.

2. Station 3: the document currently drifts past at the far left edge,
   detached from the truck. During station 3's dwell, the document should
   fly TO the truck/load, get the ✓ stamp there, then tuck into the load.

3. Exit: at the end of the journey, the truck should accelerate and drive
   off-screen right before the unpin — currently it hard-stops at the end
   marker.

---

**Result:** two real bugs fixed. ScrollTrigger was only syncing on Lenis-driven
scrolls, and captions were tied to tween markers a fast scroll frame could jump
clean over. Captions become a pure function of scroll position.
