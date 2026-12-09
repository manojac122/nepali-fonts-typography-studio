# Installation and use

## Claude Code plugin

This repository contains a `.claude-plugin/plugin.json` manifest and a skill under `skills/nepali-fonts-typography-studio/`. Install the repository using the plugin/marketplace workflow supported by your installed Claude Code version. Plugin discovery and installation commands may change between versions, so follow the current Claude Code documentation for your release.

## Use as a standalone skill

Copy the complete `skills/nepali-fonts-typography-studio/` directory into the skills location configured by your agent environment. Keep `SKILL.md` and the adjacent `references/` directory together; the skill depends on those reference files.

## Font installation

This repository does not distribute font binaries. Download fonts from their official upstream sources and review the licence included with the exact release before installing or using them. Restart the target creative application after installing fonts if necessary.

### Windows

1. Download the font package from its official source.
2. Extract it and read the included licence/readme.
3. Install the permitted `.ttf` or `.otf` files using Windows font installation.
4. Restart the target application.

### macOS

1. Download and extract the font package.
2. Open permitted font files in Font Book and install them.
3. Restart the target application.

### Linux

1. Install permitted font files in `~/.local/share/fonts/` or an appropriate system font directory.
2. Refresh the font cache with `fc-cache -f`.
3. Restart the target application.

## Nepali / Devanagari proofing

Test complete real-world Nepali words and sentences, not only isolated characters. Include pre-base and post-base vowel signs, below-base marks, reph, anusvara, chandrabindu, virama, and conjuncts such as `क्ष`, `त्र`, `ज्ञ`, and `श्र`. Check shaping, line breaks, text-box clipping, and the final exported image/video. Do not assume every font listed in a pairing supports all Devanagari glyphs.
