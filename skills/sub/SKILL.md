---
name: sub
description: Burn subtitles into a video file using the `sub` CLI tool. Use this skill whenever the user wants to add subtitles to a video, burn captions in, create TikTok-style word-by-word subtitles, add animated text to a video, or embed an SRT file into a video. Trigger even if the user says "add captions to this video", "burn subtitles in", "make TikTok subtitles", "add text to video", or mentions combining a video file with an SRT file.
---

# Subtitle Burner (`sub`)

Burns subtitles permanently into a video using ffmpeg. Takes a video + a **word-level** SRT file, groups words into short chunks, and renders styled captions directly into the video frames. Audio is copied, not re-encoded.

Source: https://github.com/drogaprogramisty/sub

## Basic usage

```bash
sub video.mp4 subtitles.srt                        # → video_sub.mp4 (static subtitles)
sub video.mp4 subtitles.srt --animated             # active word highlighted
sub video.mp4 subtitles.srt --animated --highlight-color cyan
sub video.mp4 subtitles.srt --max-words 5          # up to 5 words shown at once
sub video.mp4 subtitles.srt --font Arial
sub video.mp4 subtitles.srt -o output.mp4 -q       # quiet: prints only the output path
```

## All flags

| Flag | Default | Description |
|------|---------|-------------|
| `--animated` | off | Highlight the currently spoken word (karaoke-style) |
| `--highlight-color COLOR` | `#00A6D6` | Highlight color — name or `#RRGGBB` |
| `--max-words N` | `3` | Max words shown on screen at once |
| `--font FONT` | `Helvetica Neue` | Font name |
| `-o OUTPUT` | `<video>_sub.<ext>` | Output video path (default never overwrites: adds `-1`, `-2`, ...) |
| `-q` | off | Quiet: suppress all output except file path |

There is no font-size flag — size is computed automatically from the video dimensions.

## Subtitle modes

**Static** (default): a group of words appears, stays on screen, then the next group appears.

**Animated** (`--animated`): same grouping, but the currently spoken word is highlighted in the chosen color. Great for TikTok/Reels/Shorts.

## Behavior

- Groups split at `--max-words` or at a pause > 300 ms between words
- Font size ≈ 8% of width (vertical video) or height (horizontal); long groups wrap into two balanced lines, shrinking only if still too wide
- White text, black outline scaled with font size, bottom-center
- Vertical video (height > width) → subtitles placed at 1/3 height from bottom; horizontal → 60px from bottom

## Highlight colors

Named: `white`, `yellow`, `cyan`, `green`, `red`, `blue`, `orange`, `magenta`, `black`, or any hex: `--highlight-color "#FF6600"`

## Full pipeline: transcribe → burn

If starting from a video with no subtitles, use `stt` first to generate a word-level SRT:

```bash
stt video.mp4 -f srt --words          # step 1: word-level SRT → video.srt
sub video.mp4 video.srt --animated    # step 2: burn animated subtitles
```

The `--words` flag in `stt` is important — `sub` relies on per-word timing for grouping and highlighting.
