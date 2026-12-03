අම්මා / அம்மா / Amma
====================

[![Build][badge-build]][link-build]
[![Fontspector QA][badge-qa]][link-qa]
[![Release][badge-release]][link-release]
[![License: OFL 1.1][badge-license]][link-license]

[badge-build]: https://github.com/mooniak/amma-font/actions/workflows/build.yaml/badge.svg?branch=dev
[badge-qa]: https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fsrc.mooniak.com%2Famma-font%2Fbuild.json&query=%24.qa.pass_rate&suffix=%25&label=fontspector%20QA%20(dev%20build)&color=informational
[badge-release]: https://img.shields.io/github/v/release/mooniak/amma-font?label=release
[badge-license]: https://img.shields.io/badge/license-OFL--1.1-green
[link-build]: https://github.com/mooniak/amma-font/actions/workflows/build.yaml
[link-qa]: https://src.mooniak.com/amma-font/reports/fontspector/fontspector-report.html
[link-release]: https://github.com/mooniak/amma-font/releases
[link-license]: OFL.txt

### A typeface combining the Sinhala and Tamil letters.
### සිංහල හා දෙමල අක්ෂර දෙමුහුම
### சிங்கள தமிழ் எழுத்துரு இடையேயான தொடர்புகள்

Amma draws Sinhala and Tamil with **one set of letterforms**: Sinhala letters take
Tamil-derived shapes, so අම්මා and அம்மா look the same. The project isn't about solving the
country's political problems. It explores the graphical side of the cultural boundaries
between ethnicities in Sri Lanka, and tries to dissolve those boundaries in one chosen
context. Published by [Mooniak](https://mooniak.com/) as a free font under the SIL Open Font
License.

![Amma specimen](documentation/image1.png)
![Amma character set](documentation/image2.png)

සහජීවනය අපහසු නැත. වෙනස්කම් වෙනුවට සමානකම් දකින්නට හැකිනම් එදිනට අප දෙදෙනාටම එකම ලෝකයක ජීවත් වන්නට හැකිවනු ඇත. මම ඔබේ ලොවේත් ඔබ මගේ ලොවෙත් අනෙකෙකු කලේ අප ගොඩනැගූ සංස්කෘතිය මිස ලේ, මස්, ඇට නහර නොවේ. අපහසු වන්නේ සහජීවනය නොව , ඒ බෙදා වෙන්කරන වෙනස්කම් වල සැබෑ ස්වරූපය හඳුනා ගැනීමයි.

මේ සිංහල දෙමල අප බෙදා වෙන්කළ භාෂාවේ බාධකය හඳුනා ගැනීමක්.

சமாதானம் இயலாத ஒன்றல்ல. எம்மைச் சூழவுள்ள பொருட்களுக்கிடையே உள்ள வேறுபாடுகளை விடுத்து ஒற்றுமையினை அறிய முற்படுகையில் வாழ்க்கையில் மகிழ்ச்சி கிடைக்கின்றது. தனித்துவ குழுமங்கள் வெவ்வேறு கலாசார பாரம்பரியத்தினால் கட்டி எழுப்பப்பட்டவை. வேறுபடுவது கலாசாரமே அன்றி நாம் அல்ல. இந்த இயற்கை நியதியைப் புரிந்து கொள்கின்ற பொழுது சமாதானம் இயலாத ஒன்றல்ல.

இத்தளம் சிங்கள தமிழ் மொழிகளுக்கிடையேயான ஒன்றித்த அம்சங்களை இனங்காணுகின்ற ஒரு தேடல்.

## Get the font

- **Download:** the [Releases](https://github.com/mooniak/amma-font/releases) page. A
  pre-release named `canary` is rebuilt from every push to `dev`. It is the latest
  development work and may be broken, so don't use it in production. Its family name ends
  in `CANARY` so it can be installed next to a release.
- **Proofs and QA:** the latest development build, with type proofs and the full
  Fontspector report, is at [src.mooniak.com/amma-font](https://src.mooniak.com/amma-font/).
- **Build it yourself:** see [Building the fonts from source](#building-the-fonts-from-source).

## Font data

| | |
|---|---|
| **Version** | 2.000 |
| **Scripts** | Sinhala and Tamil, drawn as one hybrid (no Latin letters; ASCII digits and basic punctuation only) |
| **Styles** | Regular |
| **Formats** | TTF, OTF and WOFF2 (`Amma-Regular.*`) |
| **Glyphs** | 201 (194 mapped to Unicode code points: 80 Sinhala, 72 Tamil) |
| **Units per em** | 1000 |
| **Vertical metrics** | hhea 866 / −380; under review (see the port plan, D3) |
| **File size** | about 58 KB (TTF), 25 KB (OTF), 27 KB (WOFF2) |
| **Source format** | [Glyphs](https://glyphsapp.com/) 3 package (`sources/Amma.glyphspackage`) |
| **License** | [SIL Open Font License 1.1](OFL.txt) |

### Character coverage

| Range | Encoded |
|---|---|
| Sinhala (U+0D80–0DFF) | 80: all letters, vowel signs, ං ඃ ් and ෴ |
| Tamil (U+0B80–0BFF) | 72: all letters, vowel signs, digits, numbers and signs |
| Other | space, no-break space, ZWJ, ZWNJ, dotted circle, digits 0–9, basic punctuation |

The glyph set is being extended towards the Sinhala and Tamil coverage of
[Lankaverse Sans](https://github.com/mooniak/lankaverse-sans-font): conjuncts, repaya,
rakaransaya, yansaya, and the Tamil ு/ூ and ி/ீ consonant forms.
[`documentation/glyphset-gap.tsv`](documentation/glyphset-gap.tsv) lists every missing glyph,
and [`documentation/amma-port-plan.md`](documentation/amma-port-plan.md) explains the order
of work and how the hybrid design saves drawing.

### OpenType features

Generated from the [LankaGlyphset](https://github.com/mooniak/lanka-glyphsets) standard by
lankafea (`sources/lankafea.yaml`, `make features`). A rule is kept only when the font has
every glyph it needs, so each glyph added switches its rules on.

| Script | Feature | Does |
|---|---|---|
| Sinhala | `psts` | ා + ් → the ා් form used in ෝ |
| Tamil | `akhn` | ஸ்ரீ and ஶ்ரீ → the ஸ்ரீ ligature |
| both | `mark` | al-lakuna / pulli on the dotted circle and on ප |

## Building the fonts from source

```bash
python3.12 -m venv venv     # once
make build                  # fonts/ttf, fonts/otf, fonts/webfonts
make test                   # fontspector QA → out/fontspector/
make proof                  # proofs → out/proof/
make features               # regenerate the OpenType features (needs lankafea)
```

`main` holds releases; development happens on `dev`. Every push to `dev` builds the
`canary` pre-release and the proof site.

## Repository layout

- `sources/` — the font source (`Amma.glyphspackage`), build config and lankafea settings
- `documentation/` — specimens, the port plan, the glyph-set gap list, the rename map
  - `website/` — the 2013–2020 project website (keyboard demo, font tester)
  - `archive/` — the 2013 BA submission, the 2014 TypoDay paper and presentation, posters,
    the initial glyph set, the Samaroopi Wachana word list, and the 2015 FontForge build
    (`legacy-binaries/`)
- `fonts/`, `out/` — build output (not tracked)

## About

The project was started by [Pathum Egodawatta](https://pathumego.com/) in February 2013 as
the final-year personal project of the BA Graphic Design at the Academy of Design, Colombo,
under the name *Other Letter*, and presented at TypoDay 2014. It has been maintained under
Mooniak since.

### Contributions

- Glyphs and development: Denzel Rajitha, Rajitha Madhbhasha, Lasantha Deepal, Kosala Senevirathne
- Language advisory: N.K. Ashokbharan, Amreeya Mowlana, Arunothayan Ravindran

### Thanks

- Website support: Kasun Indie
- Various: Sajaan Peries, Alain Parizeau, Aaron Glasson, Sumudu Hemachandra, Diana George,
  Asele Jayarathne, Prabhath Sirisena, Natasha Perera

## License

The fonts are licensed under the [SIL Open Font License 1.1](OFL.txt).

The supplementary material and documentation in `documentation/archive/` and
`documentation/website/` is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License](http://creativecommons.org/licenses/by-nc/4.0/).

## Changelog

- **2.000 (dev, 2026-12)** — Moved to the Mooniak workflow: Glyphs package source,
  LankaGlyphset glyph names, Mooniak metadata, lankafea-generated Sinhala and Tamil
  features (ෝ, ஸ்ரீ), dotted-circle attachment, CI with canary/dev/release channels.
  Design unchanged from the 2018 source.
