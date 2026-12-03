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
| **Glyphs** | 344 (210 mapped to Unicode code points: 80 Sinhala, 72 Tamil) |
| **Units per em** | 1000 |
| **Vertical metrics** | 860 / −348 in hhea, typo and win (the 2020 design's); under review (port plan, D3) |
| **File size** | about 145 KB (TTF), 52 KB (OTF), 57 KB (WOFF2) |
| **Source format** | [Glyphs](https://glyphsapp.com/) 3 package (`sources/Amma.glyphspackage`) |
| **License** | [SIL Open Font License 1.1](OFL.txt) |

### Character coverage

| Range | Encoded |
|---|---|
| Sinhala (U+0D80–0DFF) | 80: all letters, vowel signs, ං ඃ ් and ෴ |
| Tamil (U+0B80–0BFF) | 72: all letters, vowel signs, digits, numbers and signs |
| Other | space, no-break space, ZWJ, ZWNJ, dotted circle, digits 0–9, punctuation, quotes, & @ # $ |

The glyph set follows [Lankaverse Sans](https://github.com/mooniak/lankaverse-sans-font),
kept to the minimum: Amma has only glyphs Lankaverse Sans has (plus the Tamil pulli, ZWNJ,
the dotted circle and ඃ, which text needs). Where Lankaverse draws a consonant + sign form,
Amma does too (94 Sinhala, 38 Tamil); elsewhere ි ී ු ූ ් attach as marks. **Amma has no
repaya and no rakaransaya** by design: ර්‍ + letter and letter + ්‍ර show as their plain parts.
Of Lankaverse's set (its repaya and rakaransaya forms left out) Amma has 172 of 229 Sinhala
and 110 of 183 Tamil glyphs; the rest is listed in `documentation/glyphset-gap.tsv`.
[`documentation/glyphset-gap.tsv`](documentation/glyphset-gap.tsv) lists every missing glyph,
and [`documentation/amma-port-plan.md`](documentation/amma-port-plan.md) explains the order
of work and how the hybrid design saves drawing.

### OpenType features

Generated from the [LankaGlyphset](https://github.com/mooniak/lanka-glyphsets) standard by
lankafea (`sources/lankafea.yaml`, `make features`). A rule is kept only when the font has
every glyph it needs, so each glyph added switches its rules on.

| Script | Feature | Does |
|---|---|---|
| Sinhala | `abvs`, `blws`, `psts` | the drawn consonant + ි ී ු ූ ් forms |
| Tamil | `akhn`, `abvs`, `psts` | ஸ்ரீ, consonant + ி ீ ு ூ forms |
| Tamil | `ss09` | traditional ணா னா றா |
| both | `mark`, `abvm` | pulli and ீ on the Tamil letters and the dotted circle |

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
- `documentation/` — specimens, the port plan, the glyph-set gap list, the rename maps
  (`rename-map-2020.tsv` for the 2020 source, `rename-map.tsv` for the 2018 one)
  - `website/` — the 2013–2020 project website (keyboard demo, font tester)
  - `archive/` — the 2013 BA submission, the 2014 TypoDay paper and presentation, posters,
    the initial glyph set, the Samaroopi Wachana word list, and the 2015 FontForge build
    (`legacy-binaries/`)
- `fonts/`, `out/` — build output (not tracked)

## About

The project was started by [Pathum Egodawatta](https://pathumego.com/) in February 2013 as
the final-year personal project of the BA Graphic Design at the Academy of Design, Colombo,
under the name *Other Letter*, and presented at TypoDay 2014. It has been maintained under
Mooniak since. Pathum Egodawatta and Sanjaya Ekneligoda redrew it in 2020.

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

- **2.000 (dev, 2026-12)** — The 2020 redesign (Pathum Egodawatta, Sanjaya Ekneligoda;
  from `mooniak/amma-font`) becomes the source: 545 glyphs instead of 202. Moved to the
  Mooniak workflow: Glyphs package source, LankaGlyphset glyph names, Mooniak metadata,
  lankafea-generated Sinhala and Tamil features, spacing of the 2020 ligatures finished,
  Tamil pulli anchors, CI with canary/dev/release channels. Repaya and rakaransaya
  removed. Glyph set reduced to Lankaverse Sans's (344 glyphs).
