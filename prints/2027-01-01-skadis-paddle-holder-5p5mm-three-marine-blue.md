# 2027-01-01 — Three Marine Blue SKÅDIS paddle holders with shorter hooks

- Status: completed
- Started: 2027-01-01 08:01 PST
- Completion confirmed: 2027-01-01 PST, exact finish time unknown

## Goal

Print three more copies of the [successful 5.5 mm holder](2026-12-31-skadis-paddle-holder-5p5mm-marine-blue.md)
on one plate with a shared prime tower.

## Source and provenance

PingPongMeister's [Pingpong paddle holder](https://makerworld.com/en/models/1741694-pingpong-paddle-holder#profileId-1850928),
profile 1850928, CC BY-NC-SA 4.0 checked 2026-11-02. The local Marine Blue
copy of the [shortened project](../models/skadis-paddle-holder/modified/skadis-paddle-holder-5p5mm-x2d.3mf)
supplied all three instances with the same meshes, orientation and settings.
The batch project is stored locally as
`.local/models/skadis-paddle-holder/skadis-paddle-holder-5p5mm-three-marine-blue-x2d.3mf`.

## Hardware

The live X2D showed two 0.4 mm hardened steel nozzles with Standard flow.
The camera showed an empty Textured PEI Plate. The AMS reported 6% humidity.

## Material routing

| Role | Filament | Source | Nozzle |
| --- | --- | --- | --- |
| Three holders | 2 · Bambu PLA Matte, Marine Blue | AMS A2 | Main |
| Support bodies | 2 · Same PLA | AMS A2 | Main |
| Support interfaces | 5 · Bambu Support For PLA/PETG | External | Auxiliary |

## Profile and slice

- Bambu Studio 2.9.2.65, plate 1, by layer. The three instance origins
  were (83, 100), (173, 100) and (83, 168) mm. The shared tower sat at
  the rear right.
- 212 layers at 0.2 mm, two walls, 15% grid infill, automatic 5 mm brim.
  Tree Hybrid supports at 35° with zero top Z distance and interface
  spacing. No speed or flow overrides added. Timelapse off.
- Estimate of 2h 18m 15s and 50.36 g including the tower, split between
  45.37 g PLA and 4.99 g support filament. The models accounted for 29.32 g.
  Compared with three single slices, the batch saves an estimated 23.20 g.

## Preflight

- [x] Verified three upright copies on one plate and the live X2D hardware.
- [x] Inspected the first four layers, supports under all six hook tips,
  brim and tower clearance, speed and volumetric flow.
- [x] Confirmed filament 2 for objects and support bodies and 5 for interfaces.
  Rechecked main A2 and auxiliary external mapping in the send dialog.
- [x] Jubi authorized sending once ready without another prompt. Auto Bed
  Leveling, Flow Dynamics Calibration and Nozzle Offset Calibration all
  showed Auto immediately before sending.

## Outcome

Studio confirmed a single successful send. The Device page showed the
three-holder thumbnail, 0/212 layers, a 55 °C bed target and an estimated
finish of 10:19 PST.

Studio later showed the three-holder job as Finished at 100%, layer 212/212.
The saved 3MF retained all three printable copies on one plate. Physical
fit and finish of this batch were not assessed.
