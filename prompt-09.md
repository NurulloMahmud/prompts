# Prompt 09 — Focal band + Freightliner Cascadia

---

Two fixes for the journey section:

1. STATION ELEMENTS ARE TOO HIGH — ELD box and the AI document are cropped
   by the top of the viewport, and everything above the truck sits outside
   the viewer's focal band. New vertical rule for ALL station payloads
   (integration boxes, AI doc, result cards, PAID invoice): they hover just
   above the truck — bottom edge ~50px above the container top, and nothing
   ever renders within 90px of the viewport top. The viewer's eye stays in
   the middle band of the screen; put all payoffs there. Scale down the
   crane/gantry so it fits this band too.

2. REDRAW THE TRACTOR AS A FREIGHTLINER CASCADIA SILHOUETTE (side view,
   facing right, flat SVG, same brand colors). Current cab reads as a
   cabover box on a rail car. Required anatomy, front to back:
   - Long aerodynamic HOOD (~1/3 of tractor length), gently sloping down
     toward the front; low front bumper, simple grille, headlight low on
     the bumper corner (keep the headlight-cone effect anchored there)
   - Raked-back windshield rising to the cab roof
   - Cab door with window, NAHL on the door
   - SLEEPER BOX behind the door, same height as cab, with a roof fairing
     curving back toward container height
   - Side skirt / fuel-tank block between the axles
   - Wheels: ONE steer wheel under the hood, TWO drive wheels (tandem,
     close pair) at the tractor rear under the fifth wheel
   - FIFTH-WHEEL CONNECTION: the container chassis' front must overlap the
     tractor frame directly above the drive tandems — NO gap between cab
     and trailer. Kill the full-length flat slab.
   - Container chassis: skeletal, container sits FLUSH and locked on it
     (no floating gap), small retracted landing-gear legs mid-chassis,
     tandem wheels at the trailer rear, mudflaps
   - Proportions: tractor:trailer ≈ 1:1.8, all wheels equal diameter, all
     wheels touching the road line. Keep every existing behavior (rotation,
     bob, suspension settle, load/unload animations) wired to the new art.

Reference the real Freightliner Cascadia side profile for the silhouette —
the long hood + sleeper shape is what our trucking audience recognizes.

---

**Result:** a recognisable Cascadia profile, and a hard vertical rule keeping
every station payoff inside the viewer's focal band.
