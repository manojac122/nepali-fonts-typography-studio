---
name: nepali-fonts-typography-studio
description: Master Nepali (Devanagari) and bilingual Nepali-English typography, font pairing, video title design, YouTube thumbnail lettering, cinema poster titles, broadcast lower thirds, and kinetic subtitle systems. Bundled with 1,000 concrete presets (NPF-001 to NPF-500 and NPT-001 to NPT-500) engineered for matra-safe rendering across Premiere Pro, After Effects, CapCut, DaVinci Resolve, Photoshop, Figma, and Web.
---

# Nepali Fonts & Devanagari Typography Studio (1,000 Presets)

A specialized creative production skill engineered specifically for **Nepali (देवनागरी / Devanagari)** and **bilingual Nepali + English** visual design, video editing, motion graphics, thumbnails, wedding/event branding, and broadcast graphics. Bundled with **1,000 distinct presets** across two complete reference libraries:

- `references/01-nepali-fonts-pairings-500.md`: 500 curated Nepali font selections, Devanagari + Latin bilingual pairings, weight hierarchies, and optical kerning recipes (`NPF-001` to `NPF-500`).
- `references/02-nepali-typography-styles-500.md`: 500 Nepali kinetic captions, 3D metallic/gold title effects, Shirorekha (top-bar) architectural treatments, news lower thirds, wedding layouts, and matra-safe scaling systems (`NPT-001` to `NPT-500`).

## Critical Devanagari Engineering Rules (Always Enforce)

1. **Matra & Conjunct Safe Line-Height (`1.42` – `1.55`):** Never use tight English `0.95–1.1` line-heights on Devanagari text. Always set `line-height: 1.45` (minimum `1.40`) plus `6px–10px` top/bottom box padding so upper vowel marks (`ि ी े ै ो ौ ं ँ`) and lower modifiers (`ु ू ृ ्` and half-consonant conjuncts like `क्ष त्र ज्ञ श्र द्व`) never clip.
2. **Zero Positive Letter-Spacing on Connected Shirorekha:** Never add positive `letter-spacing` (`tracking`) to standard connected Devanagari words, as it breaks the continuous horizontal top-bar (*Shirorekha* / शिरोरेखा). Keep tracking at `0em` (`0px`) unless intentionally designing a separated modern display look.
3. **Unicode HarfBuzz Shaping Engine:** Always instruct Adobe Premiere Pro / After Effects (`Preferences > Type > South Asian and Middle Eastern`), Photoshop (`World-Ready Layout`), DaVinci Resolve (`Text+`), CapCut, and Figma to use Unicode Devanagari shaping (`Noto`, `Mukta`, `Khand`, `Rozha One`, `Yatra One`, `Kalam`, `Hind`, `Eczar`) rather than broken legacy Preeti/Kantipur ANSI encodings.
4. **Bilingual Nepali + English Optical Balance:** When pairing Nepali and English on the same line, scale the English font to `88%–92%` of the Devanagari font size so Latin cap-height aligns cleanly with the Devanagari Shirorekha roofline.
5. **High-Contrast Video Readability:** For Reels, Shorts, TikTok, and YouTube thumbnails, place Nepali text inside the `9:16` central safe zone (`Y: 22%–72%`) with either a `4px` `#000000` outer stroke + soft drop shadow (`0 6px 18px rgba(0,0,0,0.85)`) or a high-contrast backdrop pill (`rgba(9, 9, 11, 0.80)`).

## Font Availability, Script Coverage, and Licensing

- This skill package contains typography instructions and preset recipes; it does **not** bundle `.ttf` or `.otf` font binaries.
- A font name in a preset is a recommendation, not proof that the current family release supports Nepali/Devanagari. Verify glyph coverage for the actual text, including conjuncts and vowel signs, before production.
- Latin display families listed as companion fonts are for the English line unless Devanagari coverage has been independently confirmed. Do not apply a Latin-only family to Nepali text.
- Obtain fonts from their official upstream sources. Check the exact release's licence and preserve required notices before redistributing any font files.
- See `docs/FONT-SOURCES.md` in the repository for source links and a licensing checklist, and `docs/INSTALLATION.md` for installation and proofing guidance.

## Preset Quality and Rendering Disclaimer

The 1,000 entries are authored design recipes and starting points, not 1,000 independently benchmarked or software-tested renderings. Do not claim that a preset has been tested in an application unless that test has actually been performed. Rendering depends on the installed font version, shaping engine, application, operating system, and export pipeline. Always proofread Nepali conjuncts, vowel signs, reph, half-forms, line wrapping, and final exports in the target application.
