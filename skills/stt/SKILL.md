---
name: stt
description: Transcribe audio or video files to text using the `stt` CLI tool. Use this skill whenever the user wants to transcribe, convert speech to text, generate subtitles, or extract spoken content from audio/video files (mp3, wav, m4a, mp4, mov, etc.). Trigger even if the user just says "transcribe this", "get the text from this audio", "make subtitles for this video", or mentions any audio/video file and wants its contents in text form.
---

# Speech-to-Text (`stt`)

Transcribes audio/video files on Apple Silicon Macs using the `parakeet-mlx` model. Fast, offline, runs locally.

## Basic usage

```bash
stt audio.mp3                    # → audio.txt (plain text)
stt video.mp4 -f srt             # → video.srt (subtitle file)
stt recording.m4a -f vtt         # → recording.vtt
stt interview.wav -f json        # → interview.json (with word-level timestamps)
stt *.mp3 -o transcripts/        # batch process all mp3s to a directory
stt file1.mp3 file2.mp3          # multiple explicit files
stt podcast.mp3 -o out.txt       # custom output path
stt audio.m4a -f srt -q          # quiet mode: only prints output path
```

## All flags

| Flag | Default | Description |
|------|---------|-------------|
| `-f {txt,srt,vtt,json}` | `txt` | Output format |
| `-o OUTPUT` | same dir as input | Output file path or directory (for batch) |
| `--words` | off | Word-level timestamps (srt/vtt/json only) |
| `-q` | off | Quiet: suppress all output except file path |

## Output formats

- **txt** — plain transcript, no timestamps
- **srt** — standard subtitle format with timestamps
- **vtt** — WebVTT format (web players)
- **json** — full result with word-level timestamps and confidence scores
- Use `--words` with srt/vtt/json to get per-word timing instead of phrase-level

## Tips

- Works with any audio/video format ffmpeg can read (mp3, wav, m4a, mp4, mov, flac, ogg, …)
- Handles files longer than 1 hour by chunking automatically
- First run downloads the model (~600 MB); subsequent runs are instant
- Apple Silicon only (uses MLX acceleration)
- For video files, audio is extracted automatically — no need to convert first
- When the user wants subtitles to later burn into a video, use `-f srt --words` so `sub` can use word-level timing for animations

## Common workflows

**Transcribe a meeting recording:**
```bash
stt meeting.m4a
```

**Generate subtitles for a video (then burn them in):**
```bash
stt video.mp4 -f srt --words    # step 1: generate word-level SRT
sub video.mp4 video.srt          # step 2: burn into video
```

**Batch transcribe a folder:**
```bash
stt ~/recordings/*.wav -o ~/transcripts/
```
