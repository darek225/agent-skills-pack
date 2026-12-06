# Visual look grading and in-situ verification

## Separate the mechanism grade from the look grade

- Report every visual result with two distinct verdicts, one for mechanism conformance such as counts, dimensions, solver error and file integrity, and one for the look of the rendered result itself.

- Never lead with PASS when only the mechanism verdict exists. Name the result mechanism-passed and look-ungraded until the look check below has run.

- Treat a delegated worker self-assessment as the lowest evidence. Read the actual render, screenshot or in-engine view yourself before relaying any verdict to the user.

## Read the visible result first

- Open the rendered image or in-engine screenshot and grade what is visibly there against the brief, naming concrete defects such as flat texture panels, perched or floating parts, exploded geometry, wrong silhouettes and missing depth.

- Check geometry gates alongside beauty renders, including self-intersections, shell crossings and corrupt or exploded meshes, because totals and triangle counts pass on visibly broken assets.

- When the visible result contradicts a numeric pass, report the contradiction plainly, downgrade the verdict and send the asset back with the visible defect named. Do not soften the downgrade into notes.

## Grade dimensions as entities, not text

- Count a dimension only when it is a dimension entity on the view itself, with a dimension line, arrows and extension lines tied to the geometry it measures.

- Do not count a value typed in a notes box, a title block, a callout list or other text as a dimension, even when the number is correct.

- Check every dimension in the composed sheet, not only in the source view, and grade any dimension hidden behind the title block, a border or another view as missing.

- When a sheet lists values as text instead of dimension lines, report dimensioning as failed and name the views that lack dimension entities, instead of passing the sheet with notes.

- Grade arcs and curves in the composed sheet as smooth or faceted, and report a faceted arc as a visible defect instead of passing it on the underlying geometry count.

## Verify in the place the work will be seen

- Count no asset, texture, placement or interface as verified until it has been seen in its final setting, such as textured in-engine, placed in the live place file, or rendered through the delivery bundle that reaches the user machine.

- Check the bindings that only exist in situ, including anchoring, texture and material bindings, and place or build sync, because a source file can be correct while the placed result falls, washes out or never appears.

- Deliver images through a channel the user can actually open and confirm the image displays before treating it as evidence.

## Report the verdict honestly

- State which verdict each claim rests on, for example mechanism grade, look grade, or in-situ grade, and name any grade that has not run yet.

- When the user eye check is the deciding gate for a milestone, say the work awaits that verdict instead of presenting an internal pass as final.

- On a failed look grade, record the visible defect and the fix it drove in the project work log so the next lane grades against it.

## Alternatives for better results

- Grade a small representative sample in situ before a bulk build or placement run, so a binding or anchoring failure costs one asset instead of thousands.

- Keep a short defect checklist from earlier failed look grades for the project and grade each new render against it before checking anything new.
