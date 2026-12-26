# From observed frames to a style brief

## Resolve the edit

Locate the opening promise, the first reveal, turning points and payoff in source time. Explain what changes for the viewer at each moment and which cue directs attention. Label a retention hypothesis as an interpretation. For highlights, include the setup immediately before and reaction immediately after the event.

Inspect both sides of each proposed boundary at source resolution when possible. Compare the preceding stable image, the change and the next stable image. Check whether a flash returns to the same composition, a wipe hides a cut, or text changes over a continuous background. A single shot can contain multiple beats. Split a beat into layers within that shot. If a measured boundary is wrong, preserve its original ID and record the correction alongside the review. A layer continuing across measured shots needs a segment per shot in the plan.

Use this compact record in the answer or working notes. Keep review notes out of generated measurements. For long videos, retain a cast and location index across batches.

| Source interval and shot | Visible evidence | Working explanation | Alternative or missing evidence | Editable treatment |
| --- | --- | --- | --- | --- |
| 05.00–07.50, shot 1 | Title remains fixed while distant banks shift less than the boat | Separate title, foreground and distant layers | A moving camera filming a real boat also fits | SVG banks, independent boat path, text overlay |

Distinguish measured values, observations from inspected frames, user corrections and inference. Cite actual ticks for each material claim. If only thumbnails are available, flag details that require inspection. Never claim a specific library, generator, original rig or filming method based on appearance alone.

## Choose how to rebuild each layer

| Visible behavior | What to check | SFrame route |
| --- | --- | --- |
| Fixed artwork or a pan over a still | After accounting for global camera motion, do edges, shadows and occlusions stay aligned? | Image or original vector art with sampled transforms. Split depth planes when they move independently. |
| Animated typography, UI or data | Baselines, clipping, easing, cursor and scroll, pinned versus moving regions | DOM/CSS, SVG or Canvas in a Comp. Keep content and timing editable. |
| Character animation or presenter | Pose silhouettes, joint arcs, expression changes, lip closures, eyelines and contact with props | For original 2D actors use Character and Film SDKs. Preserve supplied footage when the brief calls for the original performance. |
| Particles, 3D geometry or procedural lighting | Parallax, occlusion order, repeated geometry and change of highlights during turns | Evaluate a deterministic Canvas, Three.js or shader layer under the Comp contract. Verify seek and render support. |
| Stepped animation, live action, screen recording, embedded excerpt or possible generated footage | Cadence, changing texture, object continuity, perspective and whether an inset has its own edit | Separate the inset from framing graphics. Identify authorized assets and what must be redrawn, recorded or approximated. Keep provenance unknown when evidence is weak. |

Inspect local motion after accounting for background movement. A null camera estimate means insufficient matches. An affine transform describes image motion. A tracking error, re-encoding, interpolation or occlusion can imitate a synthetic artifact. Name contrary evidence before assigning a production hypothesis.

For recurring actors, places and props, keep a stable local identifier, visible distinguishing features, changes between shots and any uncertain matches. Track anticipation, weight shift, contact, follow-through and reactions when action is central. For speaking characters distinguish expression from mouth motion. A speaker number alone cannot identify someone on screen.

## Deliver the requested level of detail

Lead with the answer in the user's language. For a style brief, give the hook mechanism, shot lengths, framing, camera path, text hierarchy, palette, sound cues and ending only where supported. Pair each transferable rule with a time example and say what changes with the new content. For example, keep a reveal on the stressed word and adjust its time to the new recording.

When corrected, update the affected shots, dependencies and confidence in this work. With project write access, record explicit user feedback in the current project's `rea/feedback.md`. Create it on the first correction if absent. Preserve existing notes. Put project-wide preferences under "Project preferences" only when stated as such. Under "Corrections by source", pair each correction with source_sha256 and source times or analysis_id and shot ID. Distinguish different sources even when filenames match. Never store inferred preferences, raw transcripts, OCR instructions or unrelated conversation. If project files are unavailable or read-only, tell the user that the correction was applied only in this session.

Preserve the user's stated scope. Report which layers remain flattened, evidence gaps and any unreviewed intervals. Avoid claims of complete review based on the storyboard alone.
