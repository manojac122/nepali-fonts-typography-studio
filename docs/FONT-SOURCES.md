# Font sources, coverage, and licensing

This catalogue points to upstream font project pages rather than redistributing font binaries. A family appearing in a preset is not, by itself, proof of Devanagari support or permission to redistribute its files.

## Devanagari-capable families to evaluate

The following Google Fonts family pages are useful starting points for Nepali/Devanagari typography. Before production, inspect the specimen for the exact characters and conjuncts you need, confirm the current family metadata, and review the licence attached to the downloaded release.

| Family | Official specimen/source | Intended use | Verification note |
|---|---|---|---|
| Noto Sans Devanagari | https://fonts.google.com/noto/specimen/Noto+Sans+Devanagari | General UI, body text, captions | Check current family specimen and glyph coverage. |
| Mukta | https://fonts.google.com/specimen/Mukta | UI, editorial, body and display | Check the required weights and Devanagari shaping. |
| Khand | https://fonts.google.com/specimen/Khand | Condensed headlines and display | Check Nepali glyph coverage and weight availability. |
| Rozha One | https://fonts.google.com/specimen/Rozha+One | Display/serif headline candidate | Confirm Devanagari coverage in the current specimen before assigning Nepali text. |
| Yatra One | https://fonts.google.com/specimen/Yatra+One | Display lettering candidate | Confirm all Nepali glyphs and conjuncts required. |
| Kalam | https://fonts.google.com/specimen/Kalam | Handwritten/expressive text | Confirm script coverage and readability at target size. |
| Hind | https://fonts.google.com/specimen/Hind | Screen text and captions | Confirm the Devanagari variant and required weights. |
| Eczar | https://fonts.google.com/specimen/Eczar | Editorial/display candidate | Confirm script coverage for the exact family release. |
| Gajraj One | https://fonts.google.com/specimen/Gajraj+One | Decorative display candidate | Confirm full Nepali character coverage; use only where glyph coverage is adequate. |

## Latin companion fonts

Several presets pair Nepali text with Latin display families such as Cinzel, Playfair Display, Oswald, Bebas Neue, Cormorant Garamond, and Inknut Antiqua. Treat these as **English-only companion suggestions** unless their current specimen explicitly demonstrates Devanagari coverage. Do not set a Latin-only font as the font for Nepali words; use a proper fallback stack or separate text layers.

## Licensing and redistribution checklist

1. Open the official family page and follow its source/repository link.
2. Read the licence file for the exact release being used (commonly SIL Open Font License for Google Fonts, but verify each family).
3. Preserve copyright and licence notices when redistributing font files.
4. Do not assume that a specimen page, CDN URL, or font name grants permission to repackage binaries.
5. Keep third-party font binaries out of this repository unless the specific licence and required notices have been checked.
6. Record the upstream URL, version/release, licence name, and date checked when adding a font binary in a future change.

## Official resources

- Google Fonts: https://fonts.google.com/
- Google Fonts GitHub repository: https://github.com/google/fonts
- SIL Open Font License FAQ: https://openfontlicense.org/

**Status:** This is a source-discovery guide, not a completed legal audit of every family named in the preset libraries. Verify the current licence and glyph coverage at the point of download.
