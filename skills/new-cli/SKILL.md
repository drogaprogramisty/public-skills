---
name: new-cli
description: Scaffold a new personal CLI tool in the same style as stt, ocr, remind (single-file Python, uv tool, with a matching Claude skill). Use when the user asks to "create a CLI like stt/ocr", "make a command for X", or wants a new tool in ~/utils.
---

# New personal CLI

Follow the existing pattern exactly (reference: `~/utils/ocr`, `~/utils/remind`).

1. `~/utils/<name>/<name>.py`: argparse, `--version` via `importlib.metadata` (`<name>-cli`), `-q/--quiet`,
   errors to stderr with `Error: ...` and exit 1, `main()` entry point. Prefer zero dependencies.
2. `~/utils/<name>/pyproject.toml`: name `<name>-cli`, hatchling, `packages = ["."]`, `include = ["<name>.py"]`,
   `[project.scripts] <name> = "<name>:main"`.
3. `~/utils/<name>/CLAUDE.md`: overview, commands (install/run/ruff), key flow by function.
4. Install: `uv tool install ~/utils/<name>`; test for real, including error paths. If the tool has side effects
   (creates reminders, events, files), give test items an obvious name and delete them afterwards.
5. `~/.claude/skills/<name>/SKILL.md`: trigger-heavy description (include Polish phrasings), usage block,
   flags table, tips.
6. `~/.claude/CLAUDE.md` → `# Global Tools`: add a `## <name>` section with an example block, like the others.
7. `git init` + initial commit in `~/utils/<name>`.
