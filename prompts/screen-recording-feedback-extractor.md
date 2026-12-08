# Screen recording feedback extractor — build prompt

```
Build a CLI tool (Python 3, ffmpeg + faster-whisper) that takes a screen recording where I narrate UI changes and outputs a review report with screenshots.

Input: video file path (mp4/mov/webm), optional --lang (default auto-detect; I may speak English or Czech/Spanish).

Steps:
1. Extract audio with ffmpeg and transcribe with faster-whisper (model "small" or "medium"), with segment-level timestamps.
2. Clean filler words (um, uh, like, you know) from the text, but keep original timestamps.
3. Group consecutive segments into "feedback items": a new item starts after a pause longer than 1.5s or when I say trigger phrases like "change", "this should", "I want", "fix", "problem", "move", "rename", "remove", "add".
4. For each item, extract one frame with ffmpeg at the start timestamp + 0.5s (so the screen has settled). Save as PNG in output/frames/001.png, 002.png, etc.
5. Generate output/report.md: for each item, the frame, the timestamp (mm:ss), and the cleaned text as a short imperative change request (e.g. "Rename button to 'Save draft'").
6. Also write output/report.json with the same data.

Requirements:
- Single script, clear requirements.txt, run as: python extract.py recording.mp4
- Flags: --pause (default 1.5), --offset (default 0.5), --model (default small).
- Print progress, fail clearly if ffmpeg is missing.
- Optional: if the cursor is hard to see, don't try to detect it; just keep full frames.

Test it on a sample video and show me the output structure.
```
