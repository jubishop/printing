# SKÅDIS paddle holder

The [original X2D project](modified/skadis-paddle-holder-one-x2d-pla-support.3mf)
[held the paddle](../../prints/2026-11-02-skadis-paddle-holder.md), but the
holder leans forward on the board. The user reported a great result with
the [shorter hooks in Marine Blue PLA Matte](../../prints/2026-12-31-skadis-paddle-holder-5p5mm-marine-blue.md).
The loaded angle was not measured. The spacer remains untested.

![Side sections of the two hooks and rear view of the spacer](fit.png)

## Choosing a fit

- **Existing holders** — fit one [slip-on spacer](modified/skadis-paddle-holder-spacer-6p4mm.stl)
  per original holder. Print the frame flat as supplied, with no supports.
  Take the holder off the board. Slide the frame down the backplate with
  the two notches facing down until the top rail rests on both bars. Hold
  it against the backplate while remounting. The frame supports the lower
  edge too, moving the whole holder out 6.4 mm and leaving a 5.6 mm gap.
- **New holders** — use the [shorter-hook X2D project](modified/skadis-paddle-holder-5p5mm-x2d.3mf)
  on its own. Each horizontal bar is 6.5 mm shorter. This reduces the gap
  from 12 to 5.5 mm and the total rear projection from 18 to 11.5 mm.
  Both rounded tips retain their full 6 mm depth and 5 mm drop.

The 5.5 mm target allows about 0.4–0.5 mm of play using
[caliper measurements of a 5 mm board and a 5.45 mm IKEA hook gap](https://makerworld.com/en/models/3458200-skadis-adapter-for-ikea-malomrade-desk-pegboard)
and an [independent 5.09 mm board measurement](https://github.com/AlonRR/skadis-air/blob/main/docs/skadis-standard.md).
The actual board thickness is unknown. The spacer uses 32 whole 0.2 mm layers.

The original cradle has two braced arms and a lip about 4 mm above each
seat. It holds the paddle well. The 4.6 mm wide hooks sit 39.6 mm apart
on center. On ideal 5 mm slots spaced 40 mm apart that leaves no clearance
at the two inner edges. Centering the hooks on a 40 mm pitch would help
with binding, but the existing holders mount successfully. Both versions
retain the same spacing and cradle.

## Digital checks

The shortened project uses the [Grass Green setup](../../prints/2026-11-11-skadis-paddle-holder-grass-green.md)
from Studio 2.9.1.70. Only the straight portions of the two hook meshes
changed length. The three closed meshes unite into one solid. In a model
of 5 × 15 mm round-ended slots on 40 mm centers, both versions insert and
seat with the tips about 2.8 mm below the slots. Each spacer notch clears
its bar by 0.4 mm on each side throughout installation.

Bambu Studio 2.9.2.65 produced these local X2D estimates at 0.2 mm, two
walls and 15% grid infill.

| Plate | Time including startup | Total filament |
| --- | ---: | ---: |
| Spacer, PLA Matte only | 10m 23s | 2.93 g |
| Shorter holder, PLA Matte and support interfaces | 1h 21m 47s | 24.52 g |
| [Three shorter holders sharing one tower](../../prints/2027-01-01-skadis-paddle-holder-5p5mm-three-marine-blue.md) | 2h 18m 15s | 50.36 g |

The holder slice has continuous walls across each hook joint on 25 layers.
The object and support bodies use project filament 2 and the interfaces
use filament 5. Studio returned success and no plate warnings. On the
original and both new slices its command-line parser flagged two tool
commands in the end sequence. That sequence matches Studio's bundled X2D
0.4 mm preset exactly.

## Provenance and license

- Model: `Pingpong paddle holder`
- Creator and original profile author: PingPongMeister
- Source: [MakerWorld model 1741694, profile 1850928](https://makerworld.com/en/models/1741694-pingpong-paddle-holder#profileId-1850928)
- Exact source profile: `0.2mm layer, 2 walls, 15% infill`, plate 1
- License: [Creative Commons Attribution-NonCommercial-ShareAlike 4.0
  International](https://creativecommons.org/licenses/by-nc-sa/4.0/)
- License checked: 2026-11-02 in the live MakerWorld UI during preflight;
  both the downloaded source and saved project also embed `BY-NC-SA`.
- Original X2D project — settings adapted in Bambu Studio 2.8.2.61, original
  mesh unchanged.
- Shorter holder — local derivative created 2026-12-31 by editing the 3MF
  vertices with Python 3.14. The rounded ends moved toward the fixed hook
  roots. The project retains the Grass Green settings, names the parts,
  removes account and upstream gallery data, and uses fresh plate previews.
- Spacer — original accessory by jubishop, created 2026-12-31 as a flat
  frame with two 5.4 mm notches on 39.6 mm centers. Exported as a binary
  STL in millimeters with Shapely 2.2.0 and Trimesh 5.2.6. The diagram uses
  sections from the meshes rendered with Matplotlib 3.11.2.

The original material remains credited to PingPongMeister. Both projects,
the spacer and the diagram are distributed under the same
CC BY-NC-SA 4.0 license: attribution, noncommercial use, and share-alike apply.
No endorsement by the original creator is implied.

## Original white project settings

- Adapted the project to Bambu Lab X2D with 0.4 mm hardened-steel nozzles,
  standard flow, and Textured PEI Plate.
- Synchronized current materials and assigned white Bambu PLA Pure to the
  object. Preserved all five project filament slots so the support interface
  remains filament 5; slots 2–4 are unused by this plate.
- Enabled automatic tree supports, Tree Hybrid, at a 35-degree threshold.
  Support bodies use the object PLA; interfaces use Bambu Support For PLA/PETG
  through the auxiliary nozzle. Avoid interface filament for support body is
  enabled.
- Accepted Studio's material-pair recommendations: zero top Z distance,
  zero interface spacing, rectilinear interlaced interface, 50 mm/s interface
  speed, 5 mm initial support expansion, 3 mm branch diameter, and 7-degree
  branch diameter angle (`tree_support_branch_diameter_angle`).
- Retained one holder, 0.2 mm layers, 2 walls, 15% grid infill, and automatic
  brim configured at 5 mm. The prime tower is enabled.
- Before committing, removed the embedded `DesignerUserId` and `ProfileUserId`
  account identifiers. Creator attribution and license metadata remain.

## Original white project review

The committed ZIP passed its integrity check; XML/JSON entries parsed and
package relationships resolved. All archive content other than the two
removed metadata fields are unchanged from the saved project used for this
print. Geometry, placement, project settings, and material routing were
preserved. The archive contains no generated G-code, credentials, printer
serial numbers, network addresses, or machine-specific local paths. Gallery
images match the original download; the regenerated plate preview shows the
model, not a private camera photo.

The approximately 809 KiB project is stored directly in Git; Git LFS is not
needed for this small artifact. Its SHA-256 is
`46d2b47c014b6c3f2a29952a5821e5d8611f9c066550cfc9caa96d83f6d0550b`.

## Printing a holder

1. Open the chosen holder 3MF in Studio, retaining its project settings. Verify
   the active X2D, nozzles, Textured PEI plate and requested count on plate 1.
2. Confirm object and support-body PLA use filament 1 for the original white
   project or 2 for the shorter holders. Verify dedicated interfaces on
   filament 5. Slice and inspect supports, the first several layers, prime
   tower, and nozzle grouping.
3. Map the PLA to the currently loaded main-nozzle feed and support material
   to the auxiliary feed. The successful run used white PLA from AMS A2 and
   support material from the external spool; recheck the live inventory.
4. Set every available calibration control explicitly to Auto immediately
   before sending. These live send-dialog choices are not guaranteed by
   reopening a saved project. Obtain approval after the completed preflight.

The original white run's slice estimated 1h 33m 52s and 23.74 g total. Reopening
and reslicing with a different Studio version may change those estimates.
