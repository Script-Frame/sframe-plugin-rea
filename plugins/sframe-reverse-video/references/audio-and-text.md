# Check sound and writing against the picture

Keep three independent clocks for what the viewer sees, what the speaker says and what is heard in the mix. Align them on the same source timeline. Only request stages that contribute to the brief. Check model availability first.

| Stage | Evidence and limitations |
| --- | --- |
| `audio` | Signal onsets and peaks. Listen around a candidate to decide whether it is a breath, hit, beat or a change in ambience. Continuous sound can have no detected onset. |
| `stems` | MDX produces vocals and backing WAVs. The backing may still contain speech, music and effects together. Inspect the original mix as well. When enabled, the speech stages analyze the vocal stem. |
| `vad` | Silero estimates speech spans. Check short exclamations and pauses against the source. |
| `asr` | Whisper returns speech text with time ranges. Omit `--language` for detection or use the spoken language code. Check names, numbers, negations and code switching. |
| `speakers` | Anonymous turns and possible overlap. Compare mouth movement, off-screen narration and reaction shots. Keep uncertain assignments unresolved. |
| `ocr` | Detected lines, normalized boxes, recognition model, confidence, color and an entrance estimate. Check spelling, line breaks and timing against actual images. |

For OCR inspect `models.ocr.detector`, `models.ocr.default_scripts` and `models.ocr.recognizers` in capabilities. Choose installed models matching visible scripts with `--ocr-scripts multi,vi,korean` or another comma-separated selection. The default is `multi,vi`. Use `all` only with every recognizer installed. A model code identifies the chosen recognizer. A high score can still omit diacritics or reverse text. Inspect mixed scripts and short captions. Color, font, entrance motion and animation curves require visual confirmation.

Use the same source interval for paired readings. Speech stages accept at most one hour per run. For longer material split at pauses when possible, preserve absolute ticks, reconcile repeated words at joins and recheck speaker labels across batches. If models are missing, report their IDs and the Settings → AI Models location.

## Resolve disagreements

- If a sign follows perspective and moves behind a foreground object, associate it with the set. If text stays fixed while the camera moves, test whether it is an overlay. A new caption can appear within a single shot.
- If speech starts before a cut or continues into a reaction shot, retain the sound bridge. A translated or shortened subtitle can have its own reading interval. Preserve both original readings and identify uncertainty rather than replacing one with the other.
- Report timing in a short table with source time, observed visual cue, sound cue, measured offset and intended edit. When listening is unavailable, mark sound identity and sync as unverified.
- Separate dialogue, ambience, effects and music in the rebuild where assets permit. Reuse only authorized audio, check for doubled playback and listen across shot boundaries. For replacement sound discover `sframe-sound`. For multiple voices or lip sync discover `sframe-dubbing`. With a new performance, measure the actual take and retime the adaptation. Keep source timing in the evidence plan.

JSON timestamps use source ticks. The exported `packaging/subtitles.srt` contains lines classified as subtitles, `packaging/overlays.ass` includes all detected lines, and `video/transcript.vtt` contains speech. These files and `stems/vocals.wav` and `stems/music.wav` already start at the beginning of the selected range.
