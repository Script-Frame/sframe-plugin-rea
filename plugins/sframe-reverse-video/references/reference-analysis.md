# Collect evidence

## Local media

Check `sframe rea capabilities --json` and inspect `result.stages` and `result.models`. A CLI without the rea command needs a compatible build. Run from the target project so each completed run gets its own directory in `rea/runs/`. Outside a project, supply an explicit new `--output` directory. Use explicit stream indices for ambiguous sources and source ticks for a trim. For example, to analyze only the picture from second 5 up to second 11, run

```sh
sframe rea analyze ./reference.mp4 --start-ticks 600000 --end-ticks 1320000 --stages shots --json
```

Use the exact returned `result.output` path for `run`. Keep the original video in its current location.

```sh
run="<result.output>"
sframe rea shots "$run" --limit 20 --json
sframe rea report "$run" --format html --json
```

Select additional stages in that same analysis when supported. Shots are always measured. For a narrated reference with Vietnamese captions and Japanese dialogue a possible configuration is `--stages shots,audio,ocr,asr,vad --ocr-scripts vi --language ja`. A silent source can still use shots, motion and OCR. Only request motion when available. Use [audio and text](audio-and-text.md) for model selection.

Read `manifest.json` for completed stages and counts. Start with `VIDEO.md` and `video/timeline.md`. The storyboard covers up to 48 shots. For detail use `video/shots/<id>.md`, `frames/<id>/<tick>.webp` and targeted pages. The page commands are `shots`, `motion`, `audio`, `ocr`, `asr`, `vad` and `speakers`. Use the same arguments as the shots example. Pass `next_cursor` to `--cursor` on the same page type and analysis until null for complete coverage. Use `breakdown.json` for precise cross-checks. Keep measurements unchanged.

## Attached Editor

Use `sframe_rea_capabilities` and the exact Library video source returned by `sframe_library_list_clips`. Send `session_id` with each call. In `sframe_rea_analyze`, stages and ocr_scripts are string arrays, language is a string. Use `start_ticks`, `end_ticks`, `video_stream` and `audio_stream` as needed. Keep files and URLs out of the source field.

Poll `sframe_rea_status` with job_id until completion, failure or cancellation. On completion use result.analysis_id for `sframe_rea_shots`, `sframe_rea_motion`, `sframe_rea_audio`, `sframe_rea_ocr`, `sframe_rea_asr`, `sframe_rea_vad` and `sframe_rea_speakers`. Use cursor and limit as for CLI. Request `sframe_rea_report` without a shot for storyboard or with both shot_id and a tick listed in keyframes_ticks for a measured image. For other source ticks use `sframe_preview_capture_source` if available, with session_id, source, expected_revision and clip-local positions_ticks.

There is one active analysis slot. Use `sframe_rea_cancel` to stop the job. A new accepted job replaces the previous session bundle. Finish reading relevant evidence and validating the plan before replacing it. For durable results, call `sframe_rea_save` once after completion with the same session_id and analysis_id, before another analysis or session closure. This requires an edit attachment and authorization to save in the project. Use its project-relative `output` to locate the saved bundle. If the tool or edit access is unavailable, explain that the analysis is temporary. Never bypass read-only access.
