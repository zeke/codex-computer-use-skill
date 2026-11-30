# AGENTS.md

This repo ships one Markdown skill. Keep the stock Computer Use workflow in `skills/computer-use/SKILL.md` and phone-specific guidance in its linked reference. Don't add drivers, install scripts, or personal fixtures.

## Before committing

- Check skill frontmatter against the [Agent Skills specification](https://agentskills.io/specification), check relative links, and run `git diff --check`. There is no build, typecheck, or configured linter.
- When changing instructions, rerun the relevant test below. Record whether it passed or was blocked, and don't claim a speedup without a comparison.
- Update this file whenever a meaningful project change affects these instructions or checks.

## Regression checklist

- Mac: open a new Finder window, navigate to `/Applications/Utilities`, verify its title, close only that window.
- Mirrored iPhone: enter `7+8` in a clean Calculator state without evaluating, verify it visually, then clear it to zero. For text, try mixed case, punctuation, and an accented character in a harmless field, check for exactness, then clear it.
- For performance, compare the same task from the same state with and without the skill. Count correct completions without unintended changes first, then median end-to-end time, tool calls, and retries. Record permission waits separately. Don't retain personal screen contents.
