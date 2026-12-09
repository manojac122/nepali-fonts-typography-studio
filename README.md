# Nepali Fonts & Typography Studio

**Nepali typography, Devanagari font pairing, and bilingual Nepali-English design presets for creators.** A Claude Code skill/plugin for designing Nepali text in YouTube thumbnails, video titles, motion graphics, posters, subtitles, lower thirds, social media creatives, and editorial layouts.

> Search terms: Nepali fonts, Nepali typography, Devanagari fonts, Nepali font pairing, Nepali graphic design, Nepali video editing, Devanagari typography presets, Claude Code typography skill.

## What's included

- **500 font-pairing and layout presets** (`NPF-001`–`NPF-500`)
- **500 typography and motion-treatment presets** (`NPT-001`–`NPT-500`)
- Devanagari shaping, matra-safe spacing, Shirorekha, and bilingual hierarchy guidance
- Font-source and licensing notes in [`docs/FONT-SOURCES.md`](docs/FONT-SOURCES.md)
- Installation guidance in [`docs/INSTALLATION.md`](docs/INSTALLATION.md)

## Important distinction: presets are not font files

This repository contains typography instructions and preset recipes. It does **not** bundle `.ttf` or `.otf` font binaries. Font names in presets are suggestions, not a guarantee that every named family supports Devanagari. Check each family's specimen and glyph coverage before using it for Nepali text. Some Latin display families are intended only for the English companion line.

The 1,000 presets are authored design recipes, not 1,000 independently benchmarked or software-tested renderings. Rendering depends on the installed font version, shaping engine, application, operating system, and export pipeline. Always proofread Nepali conjuncts, vowel signs, reph, half-forms, and line wrapping in the target application.

## Repository layout

```text
.claude-plugin/plugin.json
skills/
  nepali-fonts-typography-studio/
    SKILL.md
    references/
      01-nepali-fonts-pairings-500.md
      02-nepali-typography-styles-500.md
docs/
  FONT-SOURCES.md
  INSTALLATION.md
LICENSE
```

## Install as a Claude Code plugin

Use the plugin/marketplace installation flow supported by your Claude Code version. If using the skill directly, place the `nepali-fonts-typography-studio` directory in your configured skills location. See [`docs/INSTALLATION.md`](docs/INSTALLATION.md).

## Basic usage

Ask for a Nepali YouTube thumbnail, documentary title, bilingual lower third, subtitle system, poster, or typography pairing. State the platform, aspect ratio, exact text, tone, and target software. The skill will consult the reference presets and adapt them to the brief.

## Contributions

Contributions that add font families should include the official source, supported scripts/glyph coverage evidence, licence link, and a note on whether the family is suitable for Devanagari, Latin, or both.

## Licence

The original documentation and preset text in this repository are licensed under the MIT License unless otherwise noted. Third-party font software, trademarks, and linked resources remain under their respective owners' licences. This repository does not relicense third-party fonts.
