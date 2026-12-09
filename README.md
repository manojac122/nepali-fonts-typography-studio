# Nepali Fonts & Typography Studio

**Nepali (Devanagari) typography, font-pairing guidance, and 1,000 authored design presets for Nepali-English layouts, YouTube thumbnails, video titles, motion graphics, subtitles, posters, and Claude Code.**

Nepali Fonts & Typography Studio is a creative reference toolkit for designers, video editors, motion designers, content creators, and developers who work with Nepali text alongside English. It focuses on practical typography decisions: script-aware font selection, bilingual hierarchy, readable layouts, title treatments, captions, and production proofing.

## What is included

- **500 font-pairing and layout recipes** (`NPF-001`–`NPF-500`).
- **500 typography and visual-treatment recipes** (`NPT-001`–`NPT-500`).
- Nepali (Devanagari) and Nepali-English design guidance.
- Guidance for YouTube thumbnails, video titles, lower thirds, subtitles, posters, social graphics, and editorial layouts.
- A Claude Code skill/plugin structure with installation notes.
- Font-source and licensing guidance.

> **Preset status:** These are authored design recipes and starting points. They are not 1,000 independently benchmarked or application-tested renderings. Always test the chosen font, text shaping, spacing, and export in your target software.

## Important: font names are not proof of Devanagari support

This repository contains instructions and preset text. It does **not** bundle `.ttf` or `.otf` font files. A font name in a pairing is a suggestion, not a guarantee that the current release supports Nepali glyphs. Confirm the exact font's Devanagari coverage before using it for Nepali text. Some Latin families are intended only for the English companion line. Check each font's official licence before downloading, embedding, modifying, or redistributing it.

## Repository structure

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

## Use cases

- Choose a Nepali display face and a complementary English typeface.
- Build a Nepali-English YouTube thumbnail or documentary title.
- Design captions, subtitles, lower thirds, posters, and social media graphics.
- Plan title treatments and motion-graphics typography.
- Apply script-aware proofing checks before exporting creative work.

## Install and use

See [`docs/INSTALLATION.md`](docs/INSTALLATION.md). Keep `SKILL.md` and its adjacent `references/` folder together when using the skill directly. Claude Code plugin installation steps can vary by version; use the plugin workflow supported by your installed version.

Example request:

> Create a Nepali-English documentary title card. Use the exact Nepali text I provide, recommend a Devanagari-capable display font, pair it with an English subtitle face, and give me a 16:9 layout with safe margins and export-proofing checks.

## Devanagari proofing checklist

- Confirm the font contains the glyphs required by the actual Nepali text.
- Check conjuncts, half-forms, reph, anusvara, chandrabindu, and vowel signs.
- Preserve the connected Shirorekha; avoid arbitrary tracking that damages wordforms.
- Check top and bottom clearance so marks do not clip.
- Inspect line wrapping and bilingual visual balance.
- Review the final exported image or video, not only the editor preview.

## Contributing

When suggesting a font family, include its official source, exact family/release name, licence link, and evidence of Devanagari glyph coverage. Clearly identify whether the family is suitable for Devanagari, Latin, or both. Do not upload font binaries unless redistribution is permitted by the font's licence.

## Licence

Original documentation and preset text authored for this repository are licensed under the MIT License. Third-party font software, names, trademarks, and linked resources remain subject to their respective owners' terms. The MIT licence does not relicense third-party fonts or assets.
