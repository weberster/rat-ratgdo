# Trent's Ratgo_TW board

The December 14, 2026 preservation commit retains the existing Mac board edits,
STEP assembly export, and the available KiCad backup snapshots. Earlier backup
snapshots removed by KiCad remain recoverable from Git history.

The updated connector and six-pin header references use the existing
`${EASYEDA2KICAD}` variable instead of an absolute Mac path. Set this variable
to the root of the EasyEDA-to-KiCad library on the destination machine.
The two referenced models are:

- `easyeda2kicad.3dshapes/CONN-TH_DB5.08-LI-3P-MKDSN.step`
- `easyeda2kicad.3dshapes/HDR2.54-M-LI-1X6P.step`

These source library models were not bundled: macOS denied reading their
contents during cleanup. Other existing models and footprint references also
require the original KiCad libraries. `Ratgo_TW.step` preserves the previously
exported complete assembly for viewing; it is not a new fabrication release.

Finder metadata, KiCad locks/autosaves, footprint caches, and per-user project
state are ignored. Existing local copies are retained when removed from Git.

## Validation on December 14, 2026

KiCad CLI loaded both the previous committed PCB and the preserved edited PCB.
Both had zero unconnected items and the same DRC category counts: one existing
`starved_thermal` error and eleven warnings (five silk-edge clearance, five
library-footprint issues, one silk overlap). The thermal finding is an incomplete
F.Cu thermal relief connection: two spokes required, one present. This cleanup
does not resolve that pre-existing design issue or certify the board for manufacture.
