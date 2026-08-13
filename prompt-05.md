# Prompt 05 — Journey mechanics

---

Good foundation — keep the stack, layout, captions, and parallax. Now fix six
things, in this priority order:

1. LOAD THE LOAD. At station 1, the world stops, the crane lowers the LOAD
   container onto the trailer (with a small squash/settle bounce on the truck
   suspension), THEN the world resumes. The container stays visibly on the
   trailer for the rest of the journey — it's the protagonist.

2. DWELL ZONES. Remap the timeline so each station gets: approach (world
   moves) → dwell (world nearly stops for ~15% of that station's scroll
   budget while the station animation plays) → depart. Use a master timeline
   with per-station nested timelines, not one linear tween. Station payoffs
   during dwell: #2 data lines physically plug into the truck; #3 a document
   flies to the truck, gets stamped ✓; #4 flowing dots run through the
   pipeline under the truck; #5 the container lifts OFF at delivery and a
   PAID invoice pops.

3. CAPTION CHOREOGRAPHY. Sequence: old caption out (y:-20, opacity 0,
   0.25s power2.in) fully BEFORE new caption in (y:20→0, staggered per
   line). Never both visible. Trigger each swap exactly when its station
   landmark reaches the truck's x-position, not at fixed progress fractions.

4. WHEELS. Rotate wheel spokes proportionally to world translation
   (rotation = worldX / wheelCircumference * 360), driven by the same
   scrubbed value — not a CSS spin. Wheels stop during dwell zones.
   Add a subtle constant cab bob (y ±2px sine) while the world moves.

5. FILL THE FRAME. Scale the scene up so road sits ~65-70% down the
   viewport. Add a slow-parallax sky layer: sparse stars, a thin moon,
   distant skyline silhouette in #111. Add a faint yellow headlight cone
   in front of the cab.

6. EXIT. After station 5's dwell, the truck drives OFF-SCREEN right as the
   section unpins, handing off to the next section — no dead stop.

Keep scrub:1 and Lenis as-is; the scroll feel is right.

---

**Result:** the journey rebuilt around a proxy-driven master timeline, with
approach / dwell / depart per station.
