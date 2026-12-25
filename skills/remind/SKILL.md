---
name: remind
description: Add reminders to macOS Reminders.app using the `remind` CLI tool. Use this skill whenever the user wants to create a reminder, set a reminder for a date or time, add a todo to Reminders, or be reminded about something. Trigger even if the user just says "remind me to...", "add a reminder", "don't let me forget...", "przypomnij mi...", or gives a task with a date/time they want tracked.
---

# Reminders (`remind`)

Adds a reminder to macOS Reminders.app (syncs to iPhone via iCloud). Only creates reminders; it does not list, edit or complete them.

Source: https://github.com/drogaprogramisty/remind

## Basic usage

```bash
remind "Call dentist" -d tomorrow -t 9:00        # with alert at 9:00
remind "Pay invoice" -d 2026-12-15 -l Work -p high
remind "Meeting prep" -d "2026-12-15 14:30"      # combined date+time
remind "Take out laundry" -d +45m                # 45 minutes from now
remind "Renew passport" -d 24.12                 # all-day, no alert time
remind "Buy milk" -l Shopping -n "2%, 1L"        # no date, with notes
remind "Stretch" -t 18:00                        # today if still ahead, else tomorrow
remind --lists                                   # show lists (marks default)
remind "..." -d friday --dry-run                 # preview, create nothing
```

## All flags

| Flag | Default | Description |
|------|---------|-------------|
| `-d / --date` | none | `YYYY-MM-DD`, `DD.MM.YYYY`, `DD.MM`, `today`, `tomorrow`, `+3d`, `+2w`, `monday`..`sunday` (next occurrence, never today), `+30m`/`+2h` (from now), or `"YYYY-MM-DD HH:MM"` |
| `-t / --time` | none | `HH:MM`, `9am`, `9:30pm`. With a time the reminder gets an alert; without it it's all-day |
| `-l / --list` | app default list | Target list name (must exist; check with `--lists`) |
| `-n / --notes` | none | Notes body |
| `-p / --priority` | `none` | `none`, `low`, `medium`, `high` |
| `--lists` | | Print available lists and exit |
| `--dry-run` | | Show what would be created |
| `-q` | | Quiet: errors only |

## Tips

- Prefer explicit ISO dates (`-d 2026-12-15 -t 14:30`) when converting the user's natural language: resolve "next Tuesday" or "in two weeks" yourself against today's date rather than relying on the relative keywords.
- If the user names a list, run `remind --lists` first when unsure of the exact name (list names are case-sensitive and follow the system language, e.g. the default list is "Przypomnienia" on a Polish Mac).
- Several reminders → call `remind` once per reminder.
- If it fails with an authorization error, the user must allow the terminal app under System Settings → Privacy & Security → Automation → Reminders.
