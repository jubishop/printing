# 2026-12-22 — One white spool-center desiccant holder

Started around 7:49 p.m. PST. On December 23, after reconnecting to the
X2D, Studio showed this job finished at layer 325 of 325. Physical fit
and whether the printer switched spools are unverified.

## Goal and source

Print one container and screw lid in white PLA for a PETG Basic White
spool. Use Mono98's [Bambu spool container, profile
1084332](https://makerworld.com/en/models/1090858-dessicant-or-weight-container-for-bambu-lab-spool#profileId-1084332).
The [model recipe](../models/spool-desiccant-holder/README.md) records
the Standard Digital File License checked November 8, 2026.

The local `one-white-spool-holder-x2d.3mf` retains one pair from the
red X2D project. Both parts keep the original scale and orientation,
with the lid centered at (88, 128) mm and the body at (168, 128) mm.
No model or G-code is stored in Git.

## Setup and preflight

- Bambu Studio 2.9.2.65, Bambu Lab X2D, two standard-flow 0.4 mm
  nozzles. The live camera showed a clear Textured PEI plate.
- Both parts use Bambu PLA Pure, Pure White (17100), on the main
  nozzle. Studio proposed A4. Jubi wanted to use the nearly empty
  spool first, so the final mapping was A3. AMS filament backup was
  enabled, with A3 and A4 in the same refill group.
- 0.20 mm Standard, two walls, 15% grid, automatic brim, by layer.
  No supports or auxiliary filament. The preset uses a 220 °C nozzle
  and 55 °C plate. No speed or flow overrides.
- Layers 1–5 each showed two connected perforated footprints about
  70 mm across with 10 mm of clearance between them. Studio estimated
  41.94 g (14.06 m) and 2h 52m for the pair.
- Bed leveling, flow dynamics and nozzle offset were all set to Auto
  in the final send dialog. Timelapse was off.
