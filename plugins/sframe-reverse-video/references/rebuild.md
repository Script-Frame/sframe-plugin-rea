# Rebuild from source observations

## Decide the scope

For a faithful reconstruction, preserve the measured cut, frame layout and intentional sound offsets. For a style adaptation, describe what will carry over and what will change. In both cases keep the measured reference plan separate from the new creative timing. An agent authors the plan and the Comp. REA validates the plan against the source.

Inventory each needed element as supplied, reusable with permission, newly authored, approximated or blocked. For an all-code Comp, keep the reference video and captured full frames out of the delivered layers. When retaining authorized footage, identify which edits remain flattened. Keep separately editable text, foreground, environment and sound accessible.

## Plan from one image

For `source_kind: "image"`, choose a positive Comp duration for the requested result at 120000 ticks per second. The source range [0, 1) represents a single observation. Use `shot_id: 1` and `evidence_ticks: [0]` for every layer, including late entrances. Keep each layer inside the Comp, keyframes local to its start, overlapping layers at distinct z values and `audio_cues: []`. Compare the assembled layout to the original image at a representative Comp frame.

Validate with `sframe rea validate "$run" --plan "$run/plan.json" --json` or `sframe_rea_validate`. Continue to [graphics selection](#choose-graphics-for-each-layer). Do not claim measured perspective or occlusion changes from a single view. Use an explicit `model_3d` kind for intentional 3D work and document assumptions about hidden geometry.

## Map video time and layers

Use 120000 ticks per second and half-open intervals. Subtract the measured range start once to obtain Comp time. Subtract the layer's Comp start again for its keyframes. Use a separate layer ID within each shot, split at the shot boundary, preserve continuity through shared actor or asset identifiers and give simultaneous layers distinct z values. Higher z is in front. Keyframes increase strictly within the layer. Keep center_x, center_y and opacity keyframe values between 0 and 1.

This example uses source ticks [600000, 1320000), a cut at 900000 and a measured audio onset at 612000. Replace all observations with those from the current source.

```json
{
  "schema_version": 1,
  "mode": "rebuild",
  "duration_ticks": 720000,
  "layers": [
    {"id":"river-a","kind":"svg","shot_id":1,"start_ticks":0,"end_ticks":300000,"z":0,"evidence_ticks":[600000],"params":{}},
    {"id":"title","kind":"text","shot_id":1,"start_ticks":0,"end_ticks":300000,"z":1,"evidence_ticks":[750000],"params":{"opacity":[{"at_ticks":0,"value":0},{"at_ticks":150000,"value":1}]}},
    {"id":"river-b","kind":"svg","shot_id":2,"start_ticks":300000,"end_ticks":720000,"z":0,"evidence_ticks":[900000],"params":{}},
    {"id":"boat","kind":"svg","shot_id":2,"start_ticks":300000,"end_ticks":720000,"z":1,"evidence_ticks":[900000,1316000],"params":{"center_x":[{"at_ticks":0,"value":0.2},{"at_ticks":416000,"value":0.8}]}}
  ],
  "audio_cues": [{"at_ticks":12000,"action":"review","evidence_ticks":[612000]}]
}
```

Every shot needs coverage. Each layer's evidence ticks must be inside its source interval. For audio_cues, cite only observed audio_events, including the exact source tick corresponding to at_ticks. Keep other cues in review notes. With no measured onsets use an empty array. For a saved run, write the plan to a new file alongside the measurements. With `run` set to the analysis output directory, validate with `sframe rea validate "$run" --plan "$run/plan.json" --json` or `sframe_rea_validate` with session_id, analysis_id and the plan object. Fix rejected timing or evidence before authoring. Validation cannot prove visual similarity or that an asset exists.

## Choose graphics for each layer

Check `sframe rea capabilities --json` or `sframe_rea_capabilities` for
`graphics.strategies`. If absent, report that this build lacks automatic
recommendations. Use the [shot review](shot-review.md#choose-how-to-rebuild-each-layer)
to choose explicit layer kinds and validate timing. Skip the automatic steps below.

On supported builds, compare each shot's `graphics.samples` and
`graphics.candidates` with the actual images. If the saved analysis predates
these fields, request a new analysis when pixel measurements are required.
Use the reported source ticks. A whole-frame signal cannot identify a layer in
a composite. Treat residual motion as a reason to inspect depth. A moving flat
sprite or bad track can produce the same signal.

Use `kind: "auto"` in the plan to request a measured recommendation. For
overlapping layers, add the relevant `visual_features` array to each layer.
Use feature names from capabilities. For example, cite two distinct measured
times for `["perspective_change", "occlusion_change"]` when a turning object
reveals a different face. Keep an editable title on a separate layer using
`["editable_text"]`. Retain a specific kind when required by the brief.
Supply top-level `available_renderers` only when the target's limits are known.

Read the `graphics` array from validation. For `review`, inspect the indicated
frames, split the layers or add observations and validate again. For `blocked`,
report the missing renderer before changing the approach. For `recommended`,
review the library contract in the installed Comp skill, pin dependencies and
test the indicated behavior. Check Preview, backward seeking and worker output
at matching ticks. Never claim a library was detected in the original export
or that a successful plan validation proves renderer compatibility.

## Build in SFrame

- Discover `comp` for the package contract, `sframe-media` for source assets and `sframe-edit` for authorized Timeline changes. Preserve existing edits. Use a fresh `sframe comp init <id> --duration-ms <ms> --json` in the target project for a new Comp. Keep the generated HTML, data-sframe-sdk, pinned dependencies and stylesheet. Use the installed SDK contract for mount, renderFrame and dispose. Derive animation deterministically from timeTicks. Test seeking backwards.
- For film, follow `sframe-filmmaking` and confirm the narrative screenplay revision before production. For animated 2D actors resolve `sframe-character` and `sframe-film`. Keep reusable actors, rigs, skins and actions independent of shot placement. Let Film control layering, framing, time and camera. Use templates as technique references only. Verify the pinned SDK supports the chosen API.
- Keep a coordinated sequence in one Comp when appropriate. Use named Timeline tracks for independently edited material when requested. Reuse clip-local offsets correctly when placing, trimming or changing speed. Do not duplicate the same audio in the Comp and Timeline.

## Verify and deliver

Run `sframe fingerprint <directory>` and `sframe validate-comp <directory> --json`. Resolve `sframe-cli` and read its `references/frame-comparison.md`. Compare snapshots at the first visible frame, both sides of cuts, motion extrema, caption entrances and exits and the last visible frame. Compare a reference source tick to the corresponding Comp tick. For example, a source tick of 900000 in the range above maps to Comp tick 300000. Check prior and next actual frame times rather than assuming a fixed frame rate.

When export is requested use SFrame render or Desktop Export. Review the rendered result for drift, doubled sound and layer order. For style transfers compare timing, visual hierarchy and motion behavior in relevant regions. Report observed differences, what remains editable, retained sources, blocked assets and which checks ran. If a check could not run, describe the gap.
