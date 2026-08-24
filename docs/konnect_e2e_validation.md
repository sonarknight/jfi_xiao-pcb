# Konnect E2E Validation

## Environment

- Konnect MCP: PASS — toolsets listed and schematic/board tools responded.
- KiCad UI launch: PASS — KiCad manager launched through Konnect.
- KiCad IPC reachable: PARTIAL — socket was reachable, but KiCad 10.0.5 returned `AS_UNHANDLED` for `GetOpenDocuments`.
- kicad-cli: PASS — version reported `10.0.5`.
- JuanFi firmware audit: PARTIAL — no firmware/codebase was accessible in the workspace.

## Workflow matrix

| Operation | Result | Evidence / limitation |
|---|---|---|
| Project creation | PASS | Konnect created project and three KiCad files |
| Schematic symbol placement | PASS | 32 electrical/mechanical schematic symbols placed |
| Schematic wiring / labels | PASS | Net labels added through Konnect batch wiring |
| Annotation | PASS | Explicit references used; ERC accepted the sheet |
| Footprint assignment | PASS | 30 schematic components assigned footprints |
| ERC | PASS | 0 errors, 0 warnings after power flags |
| PCB synchronization | FAIL | `GetOpenDocuments` unsupported by KiCad IPC build |
| Board outline | PASS (fallback) | File-backed Konnect fallback after KiCad fully closed |
| Component placement | PASS (fallback) | 37 footprints placed through Konnect fallback |
| Routing | NOT TESTED | PCB has zero nets because sync failed |
| Vias | NOT TESTED | No routed nets |
| Copper zones | NOT TESTED | No net table / no connected GND net |
| DRC | FAIL | 10 errors, 34 warnings; shell is not electrically connected |
| Connectivity inspection | FAIL | Schematic netlist exists; PCB net count is zero |
| 3D export | PASS | STEP exported to preliminary exports |
| Gerber export | PASS | Preliminary Gerber/drill bundle exported |
| Drill export | PASS | Excellon files exported with Gerbers |
| BOM export | PASS | Schematic BOM CSV exported |
| Pick-and-place export | PASS | Preliminary CPL CSV exported |
| Schematic PDF | PASS | PDF exported |
| PCB PDF | FAIL | `kicad-cli` exited 1 even with an explicit layer list; no PCB PDF was produced |

## Controlled recovery test

The live-IPC move/undo test could not be performed because the same KiCad IPC preflight failure prevented live board transactions. A safe file-backed recovery check was performed on the placement shell: U1 was moved from its initial placement to `(55, 50)` and the resulting coordinate was verified by the Konnect move response. No intentional electrical damage was introduced.

## Workaround

When KiCad was fully closed, Konnect's revision-aware file fallback successfully created the board outline and placed footprints. This is useful for shell construction, but it cannot replace schematic synchronization or live routing validation. Re-run the synchronization with a Konnect/KiCad pairing that supports `kiapi.common.commands.GetOpenDocuments`.
