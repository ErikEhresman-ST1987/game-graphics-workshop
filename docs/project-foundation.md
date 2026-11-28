# Game Graphics Workshop — Living project foundation
Updated 2026-11-28 | W01 foundation | Direction subject to revision

## Goal Box
Primary objective: reduce friction between human intent and attractive, consistent, reusable 2D game graphics. Enable human–AI collaboration through established browser tools, reusable assets, deterministic geometry and generative imagery where useful.
Final target: a unified workshop for objects, equipment, buildings, characters, animals, terrain, environments, sprites, animations and game scene composition. Use the simplest effective workflow, not technology for its own sake.
Requirements: iPad-first touch operation; clear embedded human instructions; AI-readable capability and export documentation; editable source projects distinct from game exports; compact transparent WebP and structured JSON where appropriate; repeatable output; no mandatory desktop software. Offline operation is not a priority.
Guardrails: not a general-purpose 3D modeler, illustration suite or game engine. Do not require all graphics to originate in 3D. Adopt before developing, adapt before rewriting, retain useful capabilities. No engine-wide commitment without evidence.

## Foundation and working method
- New repository game-graphics-workshop is independent; sprite-factory remains the working parts donor, not a migration target.
- Root index is a launcher; each studio owns its directory and dependencies. Introduce shared modules only when real reuse justifies them.
- Establish the smallest meaningful increment, test on actual iPad, inspect actual exports, record evidence and limitations, then advance. Preserve verified behavior. Apply the user's 90% success rule; propose more reliable alternatives when confidence is insufficient.
- Operator-first friction reduction: primary tasks should aim for under 30 seconds where practical; features must justify their complexity. Local ownership of source and exported files remains valuable even without an offline requirement.
- Prefer existing software and libraries, evaluate license and dependencies before adoption. Maintain upstream attribution. Do not infer capability from a library name or documentation alone.
- Human instructions belong in the UI; repository documentation is primarily for AI and development continuity. Distinguish verified, implemented but untested, proposed, and deferred. Suggest enhancements when a useful capability is absent. Do not silently invent schemas or change established goals.
- The Goal Box and roadmap are living references, not rigid constraints. Revise with user approval when evidence or needs change.

## Workshop capability map
| Studio | Purpose | Status |
|---|---|---|
| Model Rendering Studio | Import models, pose, camera, lighting, render static sprites and named animation atlases | R02a tested; W01 relocation requires regression test |
| Model Construction Studio | Assemble geometry and modular assets, precise placement, reusable GLB assemblies | Candidate; 3D Map Creator first investigation |
| Environment Studio | Terrain, settlements and landscapes | Candidate; Open World Builder investigation |
| Sprite Studio | Image processing, background removal, edge cleanup, cropping, cockpit/window cutouts, WebP | Existing Sprite Factory donor; not yet ported |
| Animation Studio | Individual image frames, alignment, onion skin, playback and export | Existing donor; retain non-3D workflow |
| Scene Editor | Layered scenes, hotspots, editable projects, placement JSON, reusable visual locations | Existing donor; retain semantics, evaluate enhancements |
| Asset Library | Reusable models, components and artwork with provenance | Proposed; evaluate Kenney, Quaternius and other packs |
| Sound Studio | Game audio creation/editing | Future consideration; not committed scope |

## Development history and evidence
- Sprite Factory baseline: main image load, processing, WebP export and offline reload passed; individual animation loading, alignment, onion skin and speed passed. Offline subsequently deprioritized. Existing scene editor separates editable project files from game placement JSON; preserve that distinction.
- Research: geometry-based rendering can avoid inconsistent generative animation frames. Prior direct SVG construction and generated sprite sheets were unreliable for spacing and consistency. Consider constraint-based kitbashing, reusable connection points, placement validation; not implemented. Three.js and Babylon.js remain options; no universal engine selection.
- F01-A: adopted MIT glb2sprite as renderer foundation. Native file picker and built-in Khronos fox loader added after original drag/drop failed on iPad. Fox load/manipulation, static render, animation and multi-clip PNG/JSON export passed. Manual import of another model remains unverified.
- R01: static, animation, advanced modes tested at 1, 9 and 13 frames respectively. Advanced mode retained to preserve original features. Sweep, tilt and recoloring not separately regression-tested.
- R02: direct static WebP, WebP atlas + JSON, individual WebP frames ZIP and original PNG + JSON ZIP. Native canvas WebP failed on iPad; R02a reused Sprite Factory's jsquash WebAssembly fallback. User uploads and prior inspection confirmed static WebP, 25-frame atlas and 25 individual WebP files with metadata, alpha and consistent dimensions. Browser encoder uses quality 95 and network-loaded fallback. Actual game playback and original Animation Studio compatibility not yet verified.
- W01: relocate renderer unchanged apart from home navigation; root launcher links only to available studio. Planned studios displayed as noninteractive status entries. Verify deployment and regression before acceptance.

## Current direction and gates
1. W01 — workshop launcher, modular foundation, living documentation; verify home/studio navigation and R02a render/export regression.
2. R03 — editable project save/restore; investigate embedding or referencing model, external assets, pose, camera, lighting, materials, visibility, clips and settings. Verify actual reopen; do not promise unsupported formats.
3. R04 — game-ready JSON and integration; inspect donor schemas, validate named clips, coordinates, loop/FPS, playback and individual frame interoperability.
4. R05 — interface refinement: mode-relevant controls, touch ergonomics, clear instructions, correct stale loading status, simplify exports.
5. R06 — final renderer functional verification, including native import of a different model and advanced feature regressions.
6. F01-B — resume construction only after renderer is practical. Evaluate MIT 3D Map Creator (Vite build, GLB export, native picker; animation export limitation and touch usability unverified), then Open World Builder (AGPL license implications, terrain/content packs; GLB export unverified). Test industrial water processor: primitives, materials, snapping, grouping, editable reopen, GLB export and renderer import. Evaluate existing asset libraries before custom construction.
7. Later: assess environment, sprite, animation and scene tools capability-by-capability (retain/enhance/replace/introduce), then integrate where actual game needs justify it.

## Acceptance and open issues
Visual quality, real game usefulness, repeatability, touch usability, editable save/reopen, performance, license compatibility, WebP/JSON interoperability and regression checks. Test real assets such as industrial equipment, barn, terrain, chicken animation, cockpit and civilian character as appropriate. No claim of full workshop readiness. Current outstanding: stale loading text, mode clutter, manual model import, advanced regressions, editable renderer projects, game playback and donor interoperability. W01 runtime verification pending.

## W01 acceptance — 2026-11-28
User verified all five checks: W01 home screen, studio launch, fox loading/rendering, direct WebP export and return navigation. W01 is complete; this acceptance supersedes earlier pending status. R03 is next. Preserve a clear distinction between editable project saves and finished game exports. Investigate self-contained model/supporting asset persistence and settings restoration before implementation.


## R03a acceptance — 2026-11-28
User verified project creation and all five restoration checks: model restored without original file selection, camera angle restored, Animation mode restored, Walk and Run selected and Survey unselected, and rendering works normally. R03a is accepted for the tested embedded-animation fox workflow. Separate imported animations and attached props remain unsupported and saves with them are blocked. Individual lighting/material/visibility/pose restoration and other model formats have not been independently verified. R03b is next, followed by broader R03c verification. Interface refinement should clearly distinguish editable project ZIPs from game graphics ZIPs; user initially selected the latter during testing.
