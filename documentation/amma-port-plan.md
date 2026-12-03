# Amma: review, port to the Mooniak workflow, and how to finish it

*Prepared 2026-12-03 on the local `dev` branch of `font-repos/amma-font`. Nothing has been
pushed and no GitHub repo has been changed.*

Standards this follows: the Mooniak port recipe (`mooniak-font-tools/docs/porting-a-font.md`,
skill `mnik-port`), the naming standard (`docs/naming-standard.md`), the publishing checklist
(`docs/publishing-checklist.md`), the LankaGlyphset standard (`lanka-glyphsets`), and, as the
coverage target, the Sinhala and Tamil glyph set of **Lankaverse Sans**
(`lankaverse-sans-font`), as asked.

Contents:

1. [What Amma is (and why that matters for the workflow)](#1-what-amma-is)
2. [Review: what was in the repos](#2-review)
3. [What has been done on `dev`](#3-done)
4. [The glyph set: Amma against Lankaverse Sans](#4-glyph-set)
5. [How to optimise: a hybrid needs fewer glyphs than two fonts](#5-optimise)
6. [Decisions for the designer](#6-decisions)
7. [Working loop for each batch of glyphs](#7-loop)
8. [Moving the repo to Mooniak](#8-move)
9. [Checklist status and to-dos](#9-checklist)

---

## 1. What Amma is <a id="1-what-amma-is"></a>

Amma is not a Sinhala font plus a Tamil font. It is **one set of shapes used by both
scripts**: Sinhala letters are drawn in Tamil-derived forms, so අම්මා and அம்மா look the
same (see `documentation/image1.png`). In the source this shows as:

- **Tamil glyphs are components of Sinhala glyphs.** 24 Tamil letters and signs
  (அ இ ஈ உ எ ஒ, க ஜ ட த ந ப ம ய ர ல வ ஶ ஷ, ா ி ெ ை ்) are a single component of the
  matching Sinhala glyph (`ka-taml` = `ka-sinh`). Change one drawing and both scripts change.
- **Sinhala aspirates share their plain letter's shape.** Tamil has no aspirated letters,
  and Amma follows Tamil here: ඛ = ක, ඝ = ග, ඨ = ට, ඪ = ඩ, ථ = ත, ධ = ද, ඵ = ප, භ = බ,
  plus ණ = න, ළ = ල, ඟ = ග, ඬ = ඩ, ඳ = ද (13 Sinhala consonants are a single component of another).
- **Each script keeps its own shaping.** The glyphs are shared but the OpenType rules are
  not: Sinhala and Tamil reorder and ligate differently, so they get separate `sinh` and
  `taml` features. Separate glyph *names* (`ka-sinh`, `ka-taml`) are what let lankafea
  generate each script's rules from the standard. Merging the two into one glyph with two
  code points would save nothing in file size and would break that.

The Mooniak workflow handles this without special tools. The hybrid only changes **how many
glyphs need drawing** (section 5) and **how anchors are named** (section 5.3).

## 2. Review: what was in the repos <a id="2-review"></a>

There are three repos, not one:

| Repo | State | Font source |
|---|---|---|
| `pathumego/amma-typeface` (local: `~/src/github/pathumego/amma-typeface`) | public; Pages serves the website from `main:/docs` at pathumego.com/amma-typeface; uncommitted tidy-up in the working tree | `source/Amma-Regular.ufo`: **202 glyphs, 2018-12**, version 2.00, no OpenType features at all (`languagesystem DFLT dflt;` only), no Latin letters |
| `mooniak/amma` | **archived** ("Moved development back to original repo") | an older copy of the same project |
| `mooniak/amma-font` | public, last push 2024; 12 commits 2018–2020 | `sources/Amma.ufo`: **533 glyphs, 2020 "Update with latest direction"**, version 1.100, Abhaya-style names (`sinKI`, `sinK.halant`), 6 KB of hand-written features. **Does not build** (a component points at a missing `sinNyRa`); Sinhala spacing unfinished (consonants overlap); Tamil partly redrawn |

Also in `amma-typeface`: `fonts/Amma.ttf` is a 2015 FontForge build (v2.5.0, 719 glyphs,
a borrowed Latin, Tamil GSUB). It is older than both sources and is kept only as a reference
in `documentation/archive/legacy-binaries/`.

**This port uses the 2018 source from `amma-typeface`**, the repo named in the request and
the one its README calls canonical. It is complete for what it covers, consistent, and it
builds. The 2020 source in `mooniak/amma-font` is the designer's later direction and holds
drawings for **139 of the 267 glyphs** Amma lacks against Lankaverse Sans (section 4). Which
one is Amma from now on is decision D1 (section 6).

Findings in the 2018 source, all handled in the port unless marked:

- No features: ෝ never used the ා් glyph drawn for it; the drawn ஸ்ரீ ligature was unreachable.
- Converting to a Glyphs source gave the spacing vowel signs a GDEF mark class, which zeroes
  their advance in HarfBuzz (the known glyphsLib pitfall). Fixed with Mark/Spacing.
- `su-tamil` was an empty, unencoded placeholder. Deleted.
- The dotted circle had no anchor, so ◌් and ◌் didn't attach (fontspector FAIL). Fixed.
- Tamil ி is a zero-width copy of the Sinhala ි but wasn't classed as a mark (FAIL). Fixed.
- Three Tamil க்ஷ forms (க்ஷ், க்ஷி, க்ஷீ) are drawn but unreachable: the base க்ஷ is
  missing. **Open**: a 1-glyph job, see 5.1.
- Vertical metrics disagree (hhea 866/−380, typo 1400/−648, win 866/363, `USE_TYPO_METRICS`
  off) and don't cover ඕ (1106) or ඤ (−465). **Open**: D3.
- Glyph anchors: only ප has one (`virama`). Every other sign sits where it was drawn, so its
  position can't adapt to the letter. **Open**: 5.3.

## 3. What has been done on `dev` <a id="3-done"></a>

`font-repos/amma-font` is a clone of `pathumego/amma-typeface` (full history kept; `origin`
still points at it). Commits on `dev`, each checked with a before/after build:

| Commit | Change | Check |
|---|---|---|
| `cce4488` | Import the working tree of amma-typeface as received | — |
| `910ba8c` | Mooniak layout: `sources/`, website → `documentation/website/`, archive → `documentation/archive/`, 2015 TTF → `documentation/archive/legacy-binaries/`, `LICENSE.txt` → `OFL.txt` | moves only |
| `f672382`, `8acee4a` | Template `.gitignore`, `.templaterc.json`; `mnik template-sync` (CI workflow, Makefile, scripts, requirements) | — |
| `1a96577` | UFO → `sources/Amma.glyphspackage`; `sources/config.yaml` (static TTF + OTF + WOFF2); Mark/Spacing on the spacing signs | compare_builds: same glyphs, cmap, advances; ya start point; ඵ් uses ප's anchor |
| `ff09fa1` | LankaGlyphset names (157 renames, `documentation/rename-map.tsv`), empty `su-tamil` deleted, stale UFO userData dropped, Abhaya Libre glyph order | no rendering change in 3,303 strings |
| `4166d7d` | `fontpackage.json` (id `amma`, free/OFL, Sinh + Taml, maturity alpha, experimental) | `mnik fp check`: clean |
| `ba831ff` | Mooniak metadata: old custom parameters out, `set_metadata.py` (copyright "2013 The Amma Project Authors", designer, OFL, MNIK, fsType), `OFL.txt` header | no rendering change |
| `2586704` | Sinhala and Tamil features generated by lankafea (`sources/lankafea.yaml`, `make features`) | 41 Sinhala ෝ strings use the ා් glyph; ஸ்ரீ / ஶ்ரீ form the ligature |
| `121dd5b` | QA: dotted-circle anchor; Tamil ி as a nonspacing mark | ◌ + virama only |
| (this commit) | README, AUTHORS, CONTRIBUTORS, ARTICLE, specimen images, this plan, `glyphset-gap.tsv` | — |

Tamil isn't in compare_builds' corpus, so Tamil was checked separately: 370 strings
(every consonant × every sign, the vowels, common words) shaped against the original UFO
build. 367 are identical; the 3 that change are ஸ்ரீ, ஶ்ரீ and ◌், all intended.

Build and QA (`mnik build amma`, `mnik qa amma`) pass apart from the open items above.
fontspector FAILs left: the vertical-metric family (D3) only.

## 4. The glyph set: Amma against Lankaverse Sans <a id="4-glyph-set"></a>

Lankaverse Sans has 238 Sinhala and 183 Tamil glyphs (its Latin is left out, as asked).
Its Tamil glyphs still have pre-standard names (`tmKI`); they were mapped to standard
names (`kI-taml`) by Unicode, so both fonts are compared in LankaGlyphset terms.

| | Lankaverse Sans | Amma has | Missing | Reusable from an existing shape | Drawn in the 2020 source |
|---|---|---|---|---|---|
| Sinhala | 238 | 79 | 159 | 28 | 100 |
| Tamil | 183 | 75 | 108 | 15 | 39 |

Every missing glyph is listed in **`documentation/glyphset-gap.tsv`**, sorted by script and
level, with columns:
`glyph` (standard name), `level` (kernel/core/plus/pro from the standard; `derived` = a form
Lankaverse needs for its own letter shapes), `text`, `how` (draw / component), `note` (which
existing or shared drawing to reuse), `drawn_in_2020_source` (glyph name there).

Missing, by level:

| | Kernel | Core | Plus | Pro | Lankaverse-specific |
|---|---|---|---|---|---|
| Sinhala | 91 | 6 | 17 | 4 | 40 (+1) |
| Tamil | 44 | 30 | — | 7 | 28 |

Read the Lankaverse list as **coverage** (which text must render well), not as a glyph list
to copy. Its ligatures exist because of *its* letter shapes. ඛි is a ligature in Lankaverse
Sans because ඛ's top collides with ි there. In Amma, ඛ is ක, so ඛි needs exactly what කි
needs, and maybe nothing if ි attaches cleanly. The table's notes say where that applies.

Two notes on Lankaverse Sans itself, so they aren't copied by mistake: it names the
rakaransaya `r-sinh` (the standard name is `rasign-sinh`) and has no yansaya glyph. Follow
the LankaGlyphset names (`rasign-sinh`, `yasign-sinh`, `repha-sinh`); lankafea only wires
glyphs with standard names.

## 5. How to optimise: a hybrid needs fewer glyphs than two fonts <a id="5-optimise"></a>

### 5.1 Quick wins (no new design, hours not days)

1. **க்ஷ** (`kSsa-taml`): copy `kSs-taml` and delete its pulli. That makes the three
   drawn but unreachable forms (க்ஷ், க்ஷி, க்ஷீ) work at the next `make features`.
2. **ක්‍ෂ** (`kSsa-sinh`): Amma's ක and ෂ are the Tamil க and ஷ shapes. Make
   `kSsa-sinh` a single component of `kSsa-taml`, so one drawing serves both scripts.
3. **Aspirate twins**: 28 Sinhala gap glyphs are forms of an aspirate (or ණ ළ ඟ ඬ ඳ) whose
   plain letter's form is also missing. Draw the plain form once (`ttI-sinh`), make the
   twin a component (`tthI-sinh` = `ttI-sinh`). The `note` column names each pair.
4. **Shared Tamil ி / Sinhala ි forms**: Amma's ி *is* its ි, and 13 Tamil consonants are
   Sinhala consonants. So `kI-taml`, `tI-taml`, `pI-taml` … are the same picture as
   `kI-sinh`, `tI-sinh`, `pI-sinh`. Draw each once (in the Sinhala glyph), component it into
   the other script. That's 15 Tamil rows marked `component`.

### 5.2 Harvest the 2020 drawings (if D1 keeps the 2018 base)

The 2020 source has drawings for 139 gap glyphs: Sinhala consonant + al-lakuna forms (`sinK.halant`),
ි/ී and ු/ූ forms, රැ/රෑ, repaya (`sinReph`), rakaransaya (`sinRakar`), ~38 Tamil ு/ூ
forms (`taKU`), க்ஷ, ஸ்ரீ, the Tamil ி shape-group alternates (`taMatraI.alt1`–`alt8`,
the standard's `isign-taml.<group>` mechanism) and the traditional-orthography forms.

They were redrawn along with the base letters in 2020, so each needs a visual check against
the 2018 bases before it's adopted. Then:

```bash
# in a scratch copy: convert, then rename with the existing tool (Abhaya-style names map directly)
$PY $T/ufo_to_glyphspackage.py <2020>/sources/Amma.ufo /tmp/amma2020.glyphspackage --family Amma
$PY $T/migrate_names.py /tmp/amma2020.glyphspackage           # read the TSV, then --apply
# copy the wanted .glyph files into sources/Amma.glyphspackage/glyphs/ (plus order.plist lines),
# then: mnik glyph-order amma --write && make features && build && compare (section 7)
```

Tamil `ta*` names aren't handled by `migrate_names.py`; the gap table's last column gives the
standard name for each, or use `python -m lankafea.migrate --adopt-legacy-names --aliases …`.

### 5.3 Anchors: let signs attach instead of drawing ligatures

lankafea reports that no sign can attach. Only ප carries an anchor. The cheapest way to
legible text in both scripts is **mark positioning**: add anchors, and each sign lands
right on every letter with no new glyphs. Draw ligatures only where shapes actually collide.

Hybrid anchor rule: **put the anchors on the Sinhala base glyph, with both scripts' anchor
names.** Tamil glyphs are components of Sinhala ones and inherit their anchors.

| Sign | Sinhala mark / base anchor | Tamil mark / base anchor |
|---|---|---|
| al-lakuna / pulli | `_alSign` / `alSign` | `_virama` / `virama` |
| ි ී / ி ீ | `_iVowel`, `_iiVowel` / `iVowel`, `iiVowel` | `_isign`, `_iisign` / `isign`, `iisign` |
| ු ූ / ு ூ | `_uvowel` / `uvowel` | `_usign`, `_uusign` / `usign`, `uusign` |

Where both scripts use the same sign glyph (ි = ி), give the Sinhala base both base anchors
at the same point. A Tamil sign that is a component of a Sinhala sign (`virama-taml` →
`virama-sinh`) needs its own `_` anchor in the Tamil glyph. `virama-taml` already has
`_virama`; rename the Sinhala one to `_alSign` and add `alSign` + `virama` to the
consonants. glyphsLib then writes the `mark` feature from the anchors; `make features`
leaves it alone. (Check the exact anchor names with `lankafea validate`; it names the
missing ones.)

### 5.4 Order of work (most text fixed per glyph first)

| Phase | Work | Why first |
|---|---|---|
| 0 | 5.1 quick wins; anchors (5.3) on the 41 Sinhala consonants | unlocks the க்ஷ forms; every sign positions properly |
| 1 — Sinhala Kernel | `repha-sinh`, `rasign-sinh`, `yasign-sinh` (in lankafea's count, repha alone gates 10,684 rules, rakaransaya 1,831); consonant + al-lakuna forms only where ් collides | ශ්‍රී, ප්‍ර, ක්‍ය and every repaya word |
| 1 — Tamil Kernel | 36 native consonant + ு/ூ forms (or the `usign-taml.<group>` shape-group alternates), டி டீ, க்ஷ | Tamil ு/ூ are never plain marks: without them Tamil text is wrong |
| 2 — Core | ි/ී where they collide (shared Sinhala/Tamil drawings, 5.1-4); Grantha ு/ூ; ක්‍ෂ | |
| 3 — Plus/Pro | Sinhala ligated conjuncts (ක්‍ව ත්‍ථ න්‍ද …), Tamil traditional forms, `.alt` | style; optional for a display face |

`lankafea validate --script tamil --level 0 --font sources/Amma.glyphspackage` prints what
is still unmet at each Tamil level; `--script sinhala` gives the blockers by rule count.

## 6. Decisions for the designer <a id="6-decisions"></a>

| # | Decision | Options and recommendation |
|---|---|---|
| D1 | **Which source is Amma?** | (a) Keep the 2018 base (this port) and harvest the 2020 drawings that fit (5.2). Fast, everything stays buildable. (b) Re-port from the 2020 source if that's the intended design: it has more glyphs but needs spacing, a missing-component fix and the same port steps. The steps here are scripted, so a re-port takes about a day. **Recommendation: (a)**, unless the 2020 Tamil redraw is the direction you want. |
| D2 | **Aspirates identical to plain letters** (ක = ඛ …) | Faithful to the concept, but Sinhala text loses distinctions (කර / ඛර read the same). Keep, or add a small aspiration mark. If you add one, the twins in 5.1-3 become component + mark, still cheap. |
| D3 | **Vertical metrics** | Today: hhea 866/−380, typo 1400/−648 (+20 gap), win 866/363; glyphs reach 1106/−465. The Mooniak/GF schema is hhea = typo = win ≥ bbox with `Use Typo Metrics`: e.g. 1110/−470 (line 1.58 em). That changes line spacing from 1.246 em, so it's your call. Then `mnik fix-meta amma --write`. |
| D4 | **Tamil ீ** is spacing (553 units) but Unicode calls U+0BC0 non-spacing (fontspector WARN `mark-chars`) | Keep spacing (it's how Amma draws it), or make it a zero-width mark like ி with an anchor. |
| D5 | **ෝ** now uses the ා් glyph drawn for it; the al-lakuna sits a little further left than the loose one did | Check it in the proof; adjust `aasign_virama-sinh` if needed. |
| D6 | **Latin** | None now (digits and basic punctuation only). Lankaverse's Latin was excluded as asked. A display font for two scripts can ship without it; the Latin-related fontspector FAILs are accepted fleet-wide for Sinhala-only fonts. |
| D7 | **Licence** | `amma-typeface`'s `LICENSE.txt` is OFL 1.1 and the port keeps it (`tier: free`). But the old README said "later versions are released under GNU GPL v3", and `mooniak/amma-font` (the 2020 source) carries a GPL v3 `LICENSE`. Confirm OFL for the font before the first push to `mooniak/amma-font`. If 2020 drawings are harvested (5.2), they need to be relicensed to OFL by their authors. The Mooniak tiers allow only OFL (free) or the Mooniak EULA (premium). |

## 7. Working loop for each batch of glyphs <a id="7-loop"></a>

```bash
W=~/src/github/mooniak/font-repos/mooniak-font-tools; PY=$W/.venv/bin/python; T=$W/tools/font-migration
cd ~/src/github/mooniak/font-repos/amma-font
fontmake -g sources/Amma.glyphspackage -o ttf -i --no-production-names --output-dir /tmp/before
# … draw / paste glyphs in Glyphs.app (standard names), close the font …
$PY -m mnik glyph-order amma --write          # from $W
make features                                 # lankafea switches on the rules the new glyphs allow
git diff --stat                               # keep only fontinfo.plist from make features (see note)
fontmake -g sources/Amma.glyphspackage -o ttf -i --no-production-names --output-dir /tmp/after
$PY $T/compare_builds.py /tmp/before/Amma-Regular.ttf /tmp/after/Amma-Regular.ttf   # Sinhala
lankafea validate --script tamil --level 0 --font sources/Amma.glyphspackage
lankafea validate --script sinhala --font sources/Amma.glyphspackage
$PY -m mnik build amma --channel canary && $PY -m mnik qa amma          # from $W
git commit                                    # one batch per commit, message says what and why
```

Note on `make features` with this source: lankafea re-serialises every `.glyph` file
(empty `background = {}` blocks), rewrites `order.plist` quoting and adds Weight/Width
axes to the single master. Restore those (`git checkout -- sources/Amma.glyphspackage/glyphs
sources/Amma.glyphspackage/order.plist`) and drop the `axes`/`axesValues` blocks from
`fontinfo.plist`, keeping only the feature code. Opening and saving the font once in
Glyphs.app should normalise the glyph files and stop the churn.

Tamil isn't in compare_builds' corpus: shape a Tamil list (every consonant × sign) with
HarfBuzz in both builds, as was done for this port (section 3).

## 8. Moving the repo to Mooniak <a id="8-move"></a>

The naming standard wants `mooniak/amma-font`, and **that repo already exists** with the
2018–2020 history. Recommended path, which keeps all three histories:

```bash
cd ~/src/github/mooniak/font-repos/amma-font
git remote add mooniak https://github.com/mooniak/amma-font.git && git fetch mooniak
git tag archive/2020-direction mooniak/main           # the 2020 source stays one name away
git merge -s ours --allow-unrelated-histories mooniak/main \
    -m "Join the mooniak/amma-font history (2018–2020); keep the 2026 Mooniak port tree"
$PY -m mnik check amma --gate source                  # must be CLEAR before the push
git push mooniak dev archive/2020-direction
gh repo edit mooniak/amma-font --default-branch dev
git remote rename origin amma-typeface && git remote rename mooniak origin
gh run watch -R mooniak/amma-font                     # first canary build
gh api -X POST repos/mooniak/amma-font/pages -f 'source[branch]=gh-pages' -f 'source[path]=/'
$PY -m mnik check amma --gate setup --online          # done when CLEAR
```

`-s ours` records the old history without taking any of its files. `main` stays as it is
until the first release merges `dev` into it.

Then:

- `pathumego/amma-typeface`: add a README line pointing at `mooniak/amma-font` and archive
  it. Its Pages site (pathumego.com/amma-typeface, the website from `main:/docs`) keeps
  working from the archived repo. If the site should live under mooniak.com instead, it's
  `documentation/website/` here.
- `mooniak/amma` is already archived; update its description to point at `amma-font`.
- `python -m mnik registry` in mooniak-font-tools, so the registry picks up `amma`.
- Akuru shop and mooniak.com are separate gates (`--gate akuru`, `--gate website`), for later.

Each of these is an outward action. None has been done.

## 9. Checklist status and to-dos <a id="9-checklist"></a>

Done and signable after the push: `fp-clean`, `license-files`, `docs-complete`,
`readme-badges`, `template-current`, `dev-branch` (local), `config-sources`, `source-format`,
`glyph-order`, `no-build-files-tracked`, `vertical-metrics` (gate rule: line box straddles
the baseline; met), `compare-builds`.
Waiting on the push: `default-branch-dev`, `pages-live`, `local-ci-run` (run the clean-clone
sequence in `docs/porting-a-font.md` before signing).

Font to-dos, to record with `mnik check item amma add …` once the repo is registered:
D1–D7 above (designer); `kSsa-taml` (5.1); anchors (5.3); Sinhala Kernel signs
`repha-sinh`, `rasign-sinh`, `yasign-sinh`; Tamil Kernel ு/ூ forms; review
`out/fontspector/fontspector-report.md` WARNs (contour count, jaggy and semi-vertical
segments: drawing clean-up).
