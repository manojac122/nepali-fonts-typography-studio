# Installation and use

## Claude Code plugin layout

The repository includes `.claude-plugin/plugin.json` and the skill under `skills/nepali-fonts-typography-studio/`.

Use the plugin/marketplace installation flow supported by your installed Claude Code version. After installation, start a new session if required by that version and check that the skill is available.

## Use as a standalone skill

Copy the `skills/nepali-fonts-typography-studio/` directory into the skills directory configured by your agent environment. Keep `SKILL.md` and its adjacent `references/` directory together; the skill refers to those reference files.

## Font installation

This repository does not contain font binaries. Download fonts only from their official upstream sources, review the licence, install them using your operating system's font manager, and restart the target creative application.

### Windows

1. Download the font archive from the official source.
2. Extract it and inspect the included licence/readme.
3. Right-click the permitted `.ttf`/`.otf` files and choose **Install** or **Install for all users**.
4. Restart Premiere Pro, After Effects, Photoshop, DaVinci Resolve, or the application being used.

### macOS

1. Download and extract the font package.
2. Open the font files in Font Book and choose **Install**.
3. Restart the target application.

### Linux

1. Install the font files in `~/.local/share/fonts/` (or the system font directory if appropriate).
2. Refresh the font cache with `fc-cache -f`.
3. Restart the target application.

## Devanagari proofing checklist

Test real Nepali text, not only isolated characters. Include examples with pre-base vowel signs, post-base vowel signs, below-base marks, reph, anusvara/chandrabindu, virama, and conjuncts such as `क्ष`, `त्र`, `ज्ञ`, and `श्र`. Check line breaks, clipping, shaping, and exported video/image output.
