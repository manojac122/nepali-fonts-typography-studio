---
name: nepali-fonts-typography-studio
description: Create and review Nepali (Devanagari) and Nepali-English typography for YouTube thumbnails, video titles, motion graphics, subtitles, lower thirds, posters, social graphics, and editorial layouts. Use the bundled NPF and NPT reference recipes where relevant, while checking actual font script coverage and rendering in the target application.
---

# Nepali Fonts & Typography Studio

Use this skill to plan practical Nepali and Nepali-English typography. Treat the bundled presets as starting points to adapt to the user's exact text, platform, aspect ratio, visual tone, and target software.

## Reference libraries

- `references/01-nepali-fonts-pairings-500.md`: NPF-001 to NPF-500 — font-pairing and layout recipes.
- `references/02-nepali-typography-styles-500.md`: NPT-001 to NPT-500 — typography and visual-treatment recipes.

Read the relevant reference entries before recommending a preset. Do not claim a preset has been tested unless a real test has been performed.

## Workflow

1. Preserve the user's supplied Nepali wording exactly unless they ask for proofreading or rewriting.
2. Identify the output: thumbnail, title card, subtitle, lower third, poster, social graphic, print layout, or another format.
3. Confirm or infer the aspect ratio and target application. If a critical requirement is missing, ask one concise question.
4. Select a relevant NPF/NPT recipe and explain any adaptation. Do not force a preset when it does not fit the brief.
5. Recommend fonts only after distinguishing Devanagari text from the English companion text.
6. Provide concrete hierarchy, sizes, alignment, spacing, contrast, safe margins, and export checks appropriate to the output.
7. Include a proofing reminder for real Nepali text and the final export.

## Devanagari typography safeguards

- **Verify script coverage.** A font's name in a preset does not prove that it supports Nepali. Check the exact font release and required glyphs before assigning it to Devanagari text.
- **Keep connected letterforms intact.** Avoid arbitrary positive tracking across ordinary Devanagari words where it can disrupt the Shirorekha and word cohesion. Use tracking only when the chosen typeface and display treatment support it.
- **Allow vertical clearance.** Set line height and text-box padding based on the actual font metrics and text. Check upper vowel signs, lower marks, reph, half-forms, and conjuncts for clipping; do not treat one numeric line-height as universal across every font and application.
- **Use Unicode text.** Prefer Unicode Nepali text and applications with working Devanagari shaping. Do not silently convert the user's text to legacy ANSI/Preeti-style encodings.
- **Balance bilingual lines optically.** Set English size by visual cap-height and Devanagari proportions rather than applying one fixed percentage in every design.
- **Protect readability.** For video and mobile graphics, check contrast, safe zones, subtitle size, and viewing at the intended display size.

## Font licensing and availability

This skill contains design instructions and preset text, not font binaries. Obtain fonts from official upstream sources. Check the exact licence before downloading, embedding, modifying, or redistributing font files. Latin-only companion families must not be used for Nepali text unless their Devanagari coverage is verified. See `docs/FONT-SOURCES.md` and `docs/INSTALLATION.md` in the repository.

## Quality and honesty

The NPF and NPT entries are authored design recipes, not independent tests or guarantees of rendering quality. Rendering varies with font version, shaping engine, application, operating system, and export pipeline. Never claim that a font supports all Nepali glyphs or that a preset was validated in Premiere Pro, After Effects, CapCut, DaVinci Resolve, Photoshop, Figma, or a browser unless that specific test has actually been completed.

Before final delivery, proofread the exact Nepali text and inspect conjuncts, vowel signs, reph, anusvara, chandrabindu, line breaks, clipping, and the exported output.
