# Gated modeling protocol (reference-driven, gate-checked)

Build game models in gated phases where each phase ends in fixed-view renders scored
against the reference, and no phase starts until the previous gate passes. Adapted from
the blender-game-skills phased-build protocol (fixed-view clay/silhouette/wire/checker/
material review renders, silhouette IoU gates, width-profile bands, validate.py-style
checks) and a project modeling wiki (keep your own technique notes and read them
before any modeling work; they win on technique detail).

## Pipeline placement

- Iteration runs headless (Blender, MCP-driven) on the work machine; scripts and
  coordination stay there.
- Final hero renders and heavy bakes run on the most powerful machine available,
  serialized with other work through a single lock.
- Engine-side verification uses the target engine's headless tooling; in-engine
  screenshots remain the final arbiter.

## Inputs required before Phase 0

- Reference set: at minimum a front view; prefer front/side/back/three-quarter on one
  ground line. A single view is acceptable only with inferred dimensions explicitly
  marked `inferred`.
- One known real dimension for scale calibration. No known dimension, no
  build: calibrate from a stated size, a scale bar, or a class-typical dimension and
  log which.
- Target budget declared up front: per-mesh triangle cap 20,000 (Roblox MeshPart hard
  cap); practical target ≤10,000 for repeated props; character builds ≤10,742 total.
  One material per mesh, one UV set in 0-1.

## The gates

### Phase 0 — Blockout (primitives only)

- Build primary masses only, from the calibrated reference (image empties, or a solved camera). Dimension table drives the script; when a
  dimension is corrected, re-run the script, never hand-nudge.
- Render set: fixed views front / right / top / three-quarter, clay shading, plus a
  pure-black silhouette pass on white. Via MCP: `look` mode=angles,
  shading=solid for the contact sheet; silhouette via material override.
- GATE G1: silhouette IoU ≥ 0.85 in every available view; bounding-box W/H ratios
  within 5% of the reference; every landmark error ≤ 5% of total height.
  Below gate: fix the largest IoU contributor first (bounding box, then primary
  masses), re-render, re-score. No detail work before G1 passes.

### Phase 1 — Forms (secondary shapes, joins, bevels)

- Secondary forms, overlap/collar joins (never butt joints), bevel everything
  1-3% with weighted normals and Smooth-by-Angle.
- Render set: same fixed views, clay + wireframe overlay pass.
- GATE G2: silhouette IoU ≥ 0.90 in every available view; landmark errors ≤ 2% of
  height; width-profile bands match the reference within 2% at the measured heights;
  zero floaters (every part overlaps, collars, or is grounded).

### Phase 2 — Validate (mechanical, script-checked, exit-code driven)

Run a validate.py-style check script on the export candidate; any FAIL stops delivery:
- Triangle count ≤ budget declared in Phase 0 (and ≤ 20,000 absolute per mesh).
- Non-manifold edge count = 0; zero-area faces = 0; normals consistent (recalc done).
- Scale/rotation applied; forward = -Z; origin/pivot at the agreed point.
- UVs exist, inside 0-1, utilisation ≥ 75%, padding ≥ 16px at 2K / 8px at 1K.
- Exactly 1 material slot on export meshes; ≤ 4 bone influences per vertex (skinned).
- File loads clean in a fresh Blender and round-trips (export FBX, re-import, counts
  match).

### Phase 3 — Finish (texture-first, per the standing rule)

- Form pass first, finish pass second; both graded at player eye level (in-engine or
  engine-equivalent camera height/distance), never from orbit renders.
- Detail comes from textures/materials before geometry: high-to-low bake (normal/AO/
  curvature), macro variation + roughness variation on every material,
  no flat single-value materials, no visible tiling at gameplay
  distance (per-instance mapping offset/rotation).
- Render set: beauty pass under a three-point rig or studio HDRI, AgX,
  50-85mm, no DoF/bloom for grading; plus a value-check desaturated copy.
- GATE G3: side-by-side against the reference at player eye level; your
  build evidence rule applies in full — screenshots logged, 3 detail passes and a
  logic/connection pass per item (4-pass model method: silhouette, details, refine
  together, verification + texturing), and for engine targets an in-engine
  scene screenshot before the model is called done.

## Delivery

- Export with a manifest: source .blend path, script path, tri counts per mesh,
  texture files + sizes, budget declared vs actual, gate scores (IoU per view,
  landmark errors, validate output), and the render set paths.
- Revised files always under fresh versioned filenames.
- A gate that cannot be measured (e.g. no reference mask for IoU on a busy photo)
  is reported as NOT MEASURED with the overlay PNG graded visually instead — never
  silently passed (segmentation caveat).

## Failure handling

- Same gate fails twice: stop and diagnose the mechanism from the overlay/metrics
  before a third attempt (standing diagnose-before-retry rule). The usual causes, in
  order: wrong scale calibration, single-view trap (front passes, side fails),
  detail started before blockout read correctly, texture similarity masking a
  shape error.
- Report per gate: PASS/FAIL with the numbers and the render paths. A model is
  "done" only when G1, G2, validate, and G3 all pass and the manifest is written.
