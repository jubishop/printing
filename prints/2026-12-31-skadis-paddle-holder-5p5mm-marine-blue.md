# 2026-12-31 — Marine Blue SKÅDIS paddle holder with a 5.5 mm gap

- Status: completed
- Sent: 2026-12-31 19:47 PST
- Startup confirmed: 2026-12-31 19:48 PST
- Completion confirmed: 2027-01-01 PST, exact finish time unknown

## Goal

Print one [revised holder](../models/skadis-paddle-holder/README.md) to
reduce the forward lean reported with the original. Each horizontal bar
is 6.5 mm shorter, leaving a 5.5 mm board gap. The tip shape, 39.6 mm hook
spacing and paddle cradle are unchanged. No spacer was included.

## Source and provenance

PingPongMeister's [Pingpong paddle holder](https://makerworld.com/en/models/1741694-pingpong-paddle-holder#profileId-1850928),
profile 1850928, plate 1. CC BY-NC-SA 4.0 was checked on 2026-11-02.
The [shortened X2D project](../models/skadis-paddle-holder/modified/skadis-paddle-holder-5p5mm-x2d.3mf)
retained its geometry and PLA Matte preset. The local print copy changed
filament 2 to Marine Blue and updated the description and previews.

## Hardware

The X2D had two 0.4 mm hardened steel nozzles with Standard flow.
The live camera showed a clear Textured PEI Plate with four faint outlines.
The AMS reported 6% humidity.

## Material routing

| Role | Filament | Source | Nozzle |
| --- | --- | --- | --- |
| Holder | 2 · Bambu PLA Matte, Marine Blue | AMS A2 | Main |
| Support bodies | 2 · Same PLA | AMS A2 | Main |
| Support interfaces | 5 · Bambu Support For PLA/PETG | External | Auxiliary |

## Profile and slice

- Bambu Studio 2.9.2.65, 212 layers at 0.2 mm, two walls, 15% grid infill.
- Automatic Tree Hybrid supports at 35°, zero top Z distance and zero
  interface spacing. Automatic brim with 5 mm configured width and a
  separate prime tower. Timelapse off.
- Estimated 1h 21m 47s and 24.52 g including the tower, with 20.64 g of PLA
  and 3.88 g of support material. The holder alone accounted for 9.77 g.

## Preflight

- [x] Checked one shortened holder on plate 1, the X2D, both nozzles and plate.
- [x] Verified live spool types, support interface assignment and nozzle mapping.
- [x] Inspected layers 1–4, hook supports, tower clearance, speed and flow.
- [x] Received approval after preflight and rechecked Auto Bed Leveling,
  Flow Dynamics Calibration and Nozzle Offset Calibration were all on Auto.

## Outcome

Studio confirmed one successful send. The Device page showed
`skadis-paddle-holder-5p5mm-marine-blue-x2d` at layer 0/212 with the bed
heating toward 55 °C and an estimated finish of 21:09 PST.

On 2027-01-01, Studio showed the same job finished at 100%, layer 212/212.
Jubi said the holder came out great and requested [three more](2027-01-01-skadis-paddle-holder-5p5mm-three-marine-blue.md).
The loaded angle was not measured.
