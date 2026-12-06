# Research roadmap v0.1

Status: PROPOSED. No experiment is claimed complete. Revise this sequence based on evidence; individual issues define authorized work and acceptance.

## Objective

Determine whether AI-assisted, reproducible engineering design using FreeCAD and existing open-source tools is practical for small independent projects, from geometry to manufacturing preparation.

## Initial milestone — minimal end-to-end capability

| ID | Scope | Deliverable / acceptance evidence |
| --- | --- | --- |
| R01 | Environment | Document installation options and chosen compatible versions; verify FreeCAD GUI on host, execution in isolated VM and safe artifact transfer. Owner performs privileged host operations. |
| R02 | Agent–CAD integration | Compare native Python API / macro or command-line execution and existing MCP approaches against reproducibility, editability, visual feedback, security and effort. Select the simplest viable approach; do not deploy all candidates. |
| R03 | First parametric experiment (E01) | Agent creates a native FreeCAD model of a square hollow profile from synthetic dimensions; owner opens it, changes dimensions, wall thickness and length, recomputes; verify dimensions, validity and mass against an independent formula. Record reproduction steps. |

Gate: proceed beyond R03 only after the owner accepts the generated native model and reproducibility evidence. No custom harness, optimization service, CI or MCP deployment is required for this gate.

## Progressive experiments

| ID | Scope | Deliverable / acceptance evidence |
| --- | --- | --- |
| R04 | Assemblies and configuration | E02 rectangular frame, then E03 simple shelving: component reuse, adjustable dimensions and quantity, valid geometry and BOM. |
| R05 | Manufacturing quantities and economics | Cut list, material mass, synthetic unit prices and purchase quantities; account for stock lengths, kerf and waste; reconcile calculations independently. |
| R06 | Engineering analysis | Start with a simple beam benchmark; compare analytical and FEM deflection and stress. Only then assess rack load cases, stability and connection assumptions. |
| R07 | Mechanisms | E04 folding tabletop: coplanar work surfaces, floor supports, locks; verify motion, clearance and intermediate states. |
| R08 | Manufacturing preparation | Drawing package, tolerances, material specification, assembly order and tool access for a simple validated experiment. |
| R09 | Spatial design | E05 synthetic workshop: functional zones, layout, vertical storage, access and equipment envelope checks. |
| R10 | Reverse engineering and storage | E06 synthetic/public tool photographs: identify, scale and catalogue objects; verify measurements and design a simple storage panel. |
| R11 | Synthesis | Compare observed tool capabilities and workflow costs; extract validated reusable models or scripts only where warranted. |

Later candidates: alternative frame materials and joining methods, stock reuse, design space exploration, text­ile patterns and more complex structural projects. They are outside the initial milestone.

## Non-goals

No production-ready structural design, regulatory certification, universal design optimizer, custom CAD platform or new agent orchestration framework. No real private data. No advance commitment to extensions, specific solvers, MCP, Git LFS or CI; evaluate only when needed.
