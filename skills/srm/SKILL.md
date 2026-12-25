---
name: srm
description: Remove silence from audio or video files using the `srm` CLI tool. Use this skill whenever the user wants to cut out silence, trim dead air, speed up a recording, clean up a podcast or interview by removing pauses, or tighten up any audio/video file. Trigger even if the user says "remove the silences", "cut out the pauses", "trim this recording", "make this audio shorter", or points to any audio/video with unwanted silence.
---

# Silence Removal (`srm`)

Removes silent sections from audio and video files using ffmpeg. Detects silence, cuts it out, and seamlessly joins the remaining audio.

Source: https://github.com/drogaprogramisty/srm

## Basic usage

```bash
srm recording.mp3              # → recording_trimmed.mp3
srm interview.mp4              # → interview_trimmed.mp4
srm *.wav -o cleaned/          # batch process
srm podcast.mp3 -e             # only trim start/end silence, keep middle
srm video.mp4 -t -40           # more aggressive: cut quieter sections too
srm audio.wav -s 1.0           # only remove silences longer than 1 second
srm recording.mp3 -q           # quiet: only prints output path
```

## All flags

| Flag | Default | Description |
|------|---------|-------------|
| `-t / --threshold DB` | `-30.0` | Volume level (dB) below which audio is considered silent |
| `-m / --margin SECS` | `0.2` | Seconds of audio to keep on each side of a cut (natural feel) |
| `-s / --min-silence SECS` | `0.5` | Minimum silence duration to remove (shorter silences kept) |
| `-e / --edges-only` | off | Only remove silence at start and end, leave middle intact |
| `--no-stt` | off | Skip `stt` word-gap detection and use the volume threshold (`-t`) instead; srm also falls back to it when `stt` is missing |
| `-o OUTPUT` | same dir as input | Output file path or directory |
| `-q` | off | Quiet: suppress all output except file path |

## Output naming

- `video.mp4` → `video_trimmed.mp4`
- `audio.mp3` → `audio_trimmed.mp3`

## Tuning tips

**Too much being cut** (music, breathing, soft speech getting removed):
- Raise the threshold: `-t -40` or `-t -45` (more negative = less sensitive)
- Increase min silence: `-s 1.0` (only cut pauses longer than 1 second)

**Not enough being cut** (long pauses still remaining):
- Lower the threshold: `-t -25` (less negative = more sensitive)
- Decrease min silence: `-s 0.3`

**Unnatural cuts** (choppy audio):
- Increase margin: `-m 0.3` or `-m 0.5`

## Common workflows

**Clean up a recorded interview:**
```bash
srm interview.mp3
```

**Trim silence from a lecture video:**
```bash
srm lecture.mp4
```

**Remove only leading/trailing silence (keep natural pauses in speech):**
```bash
srm podcast.mp3 -e
```

**Aggressive cleanup for a fast-paced video:**
```bash
srm demo.mp4 -t -25 -s 0.3 -m 0.1
```

**Batch process multiple recordings:**
```bash
srm session*.wav -o cleaned/
```
