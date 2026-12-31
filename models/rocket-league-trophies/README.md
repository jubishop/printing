# Rocket League trophies on the X2D

## Source and permitted storage

Use TheBear's [Rocket League Trophy - Diamond II, profile
1371264](https://makerworld.com/en/models/1332625-rocket-league-trophy-diamond-ii#profileId-1371264).
The profile is named **Diamond II - 3 Plates - AMS needed for Emblem**.
The Standard Digital File License in the linked model's License section
restricts sharing the files and derivatives. Checked December 22, 2026.
Keep the downloaded models and configured projects local. This page
records settings only.

## Diamond II

1. Open the designer's 3MF in Bambu Studio and adapt its A1 mini settings
   to the X2D. Use two standard-flow 0.4 mm nozzles, the Textured PEI
   plate and 0.20 mm Standard. Preserve the scale, orientations, three
   walls, 15% crosshatch infill and automatic brim. Leave supports off.
2. Use the X2D filament presets. Set the emblem body to blue PLA Matte,
   the outline and lettering to white PLA Pure, and the base to black
   PLA Pure. Keep the prime tower for the emblem.
3. With both colors in the main AMS, use Convenience Mode if automatic
   grouping assigns one to the auxiliary nozzle. Confirm both colors
   appear under Main nozzle after slicing. See the [completed print in
   Studio 2.9.1.70](../../prints/2026-11-16-rocket-league-diamond-ii.md).

## Silver I

The local Silver I variant retains the original plate 2 base and replaces
the emblem and lettering. The [Silver I rank
reference](https://rocketleague.fandom.com/wiki/File:Silver1_rank_icon.png)
shows a hexagon with a single diagonal. The three local projects in
`.local/models/silver-i/` use the same white SILVER stem and triangular
socket. The new socket is specific to this flat-bottomed emblem.

The following estimates come from Bambu Studio 2.9.2.65. These are
digital checks. Assembly fit remains untested.

| Plate | Project or part | Main nozzle materials | Time |
| --- | --- | --- | --- |
| 1 | `Silver-I-Silver-White-X2D.3mf` | 16.89 g silver PLA Basic, 2.33 g white PLA Pure | 39m 46s |
| 1 | `Silver-I-PETG-Gray-White-X2D.3mf` | 16.35 g gray PETG Basic, 2.34 g white PETG Basic | 42m 43s |
| 1 | `Silver-I-Black-White-X2D.3mf` | 15.66 g black PLA Pure, 1.48 g white PLA Pure | 36m 33s |
| 2 | Stepped base | 27.22 g black PLA Pure | 50m 40s |
| 3 | SILVER stem | 29.92 g white PLA Pure | 1h 6m 35s |

All three projects use manual nozzle grouping and share the same PLA
base and stem. The silver and gray versions have a flush white rim on
layers 71–75. The black version has a raised white face on layers 73–75.
The first three layers of each part have one connected footprint,
excluding the prime tower. The model needs no supports.

The gray option uses two colors from the [filament inventory](../../memory/filament-inventory.md).
Match plate 1 to PETG Basic Gray (30107) and White (30106). Plate 3 uses
a separate white PLA Pure profile (17100). See the [three-plate print
record](../../prints/2026-12-22-rocket-league-silver-i.md).

Follow the [print preflight](../../memory/makerworld-workflow.md) on the
live machine. Check the physical spools against the send dialog. Studio
offered white for the silver body when no silver spool was loaded.

## Silver II replacement topper

Open `Silver-II-Topper-PETG-Gray-White-X2D.3mf` in the local
`.local/models/silver-ii/` folder. The single plate contains just the
replacement for the Silver I emblem. Reuse the black base and white
SILVER stem. The taller diagonal sits to the left of the original short
one, following the [Silver II rank icon](https://trackercdn.com/cdn/tracker.gg/rocket-league/ranks/s4-5.png).
The CAD retains the smooth hexagon, triangular pin and flush white edging.
The exported pin and shoulder matched the saved Silver I project in a
digital fit check. Keep the model and assembled preview local.

Bambu Studio 2.9.2.65 sliced this project for the X2D with a Textured PEI
plate and two 0.4 mm standard-flow nozzles. Use PETG Basic Gray (30107)
and White (30106) on the main nozzle when both are in its AMS. The
[December 31 print record](../../prints/2026-12-31-rocket-league-silver-ii.md)
includes the slice and verified assignments.
