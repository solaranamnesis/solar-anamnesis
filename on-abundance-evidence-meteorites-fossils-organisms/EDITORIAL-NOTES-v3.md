# Editorial Notes, v3

*Response to `EDITORIAL-RESPONSE.md`. Work is split into sessions of about 30 minutes and tracked in one pull request. Findings and IDs (`A-`, `Q-`, `T-`, `V-` …) refer to `EDITORIAL-NOTES.md`. Questions only you can answer are HTML comments in the manuscript that start `<!-- TODO(author):`.*

## Plan

| # | Session | Scope | Status |
|---|---|---|---|
| 1 | Setup and the first objections | This plan and PR; photograph access; literature on synthetic chondrules; A-3 and A-4; first draft of "Frequently raised Criticisms." | **done** |
| 2 | Image analysis I | Structures A–H: every cited photograph, with plane/cross-polarized pairs where they exist; new Appendix section | **done** |
| 3 | Image analysis II | Carbonaceous, non-carbonaceous and Appendix stones; fold the results back into "Frequently raised Criticisms." | **done** |
| 4 | Argument calibration | A-1, A-2, A-5 to A-16; the optical-behaviour statement at Test three (Q-1); specimen table (class, fall or find) | **done** |
| 5 | Mechanical and consistency fixes | T-table, G-7 to G-11, D-items, broken TOC anchor (X-2), self-reference (X-3), C-9 | **done** |
| 6 | Source check and close-out | V-items against your transcription repositories; final pass over the criticisms and Appendix | **done**, with gaps listed below |

### Rubric for sessions 2 and 3 (fixed before looking)

For every image, in this order:

1. **Description** of what is visible, without interpretation.
2. **Closest standard component** (chondrule type PO, PP, POP, BO, RP, GOP, C or M; CAI; AOA; metal or sulfide; matrix; fracture; alteration vein) and how well it fits.
3. **Residual:** features that component does not account for.
4. **Cross-polarized behaviour,** if a paired view exists.
5. **Verdict:** standard texture accounts for it · partly · does not · cannot tell at this resolution.

The verdicts will be reported whichever way they fall. This is an AI reading web-resolution copies, not a petrologist at a microscope.

### Census for session 3 (fixed and committed before any of these images was opened)

**Why.** Your objection to session 2: "chondrule texture" is too vague, the standard types are rarely seen, and most inclusions are something else. The rubric above reads pictures you chose; it cannot say what is common. A count at points fixed in advance can.

- **Sections:** the six observed falls already named under "The forms are terrestrial contamination": Allende, Murchison, Moss, Kainsaz, Saratov and Knyahinya. For each, the store's `hdr` (plane) and `xpl-hdr` (cross-polarized) pair; where there are several, the `hdr` file with the lowest Flickr ID and the `xpl-hdr` file of the same size that matches it.
- **Points:** a grid of 6 columns × 5 rows, at x = (i + ½)·W/6 (i = 0…5) and y = (j + ½)·H/5 (j = 0…4). A point off the rock, in a hole or in an open crack is dropped, not replaced.
- **Viewing:** a 160-pixel square around each point, plane and cross-polarized side by side, enlarged. A 320-pixel square if the body runs past it. Points from all six stones are mixed and numbered at random (Python `random.shuffle`, seed 2026) before reading.
- **What is classed:** whatever lies under the exact point. "Texture" means the arrangement of crystals and glass inside a body, not its outline.

| Code | Meaning |
|---|---|
| P | Porphyritic: distinct crystals standing in finer, glassy or dark material, inside one body |
| B | Barred: parallel plates of one crystal with darker material between |
| R | Radial: fibres or laths fanning from a point or a side |
| C | Cryptocrystalline: a smooth-edged body, uniformly too fine to show grains |
| G | Granular: small grains of similar size packed together in one body |
| A | Calcium-aluminum-rich inclusion or amoeboid olivine aggregate |
| F | A single crystal or mineral fragment |
| O | Opaque grain (metal, sulfide or other) |
| M | Fine matrix |
| **N** | **None of these: the inside is visible but fits no line above** |
| U | Cannot tell: too small, too blurred or too altered |

**Reporting.** Every point is listed with its code, per stone and in total, whichever way it falls. N and U are reported separately. Counts are by area, since large bodies are hit more often. The classifier is the AI that argued for standard textures, so each point is listed for you or a petrologist to recheck.

## Access to the photographs

- Flickr does not resolve from the AI's environment, so you do **not** need to upload anything: `solaranamnesis/solaranamnesis-store` (store.solaranamnesis.com) already holds web copies.
- A `flic.kr/p/` code is the base58 form of the Flickr photo ID, and the store filenames contain that ID. Of the manuscript's 89 photo links, 85 match a store file.
- Not found: `53521086473` ("transverse structures", cited in Structures A and B) and `52957293510` ("annotated version"). The fourth miss is the third-party fusulinid figure. **If you want the first two analysed, please add them to the store.**
- Album links (`flic.kr/s/…`) cannot be expanded from here; albums will be matched by stone name.
- Images are read into a temporary folder and are not copied into this repository.

## Published photographs of synthetic chondrule textures

Requested for A-3 and A-4. **The answer is yes: such work exists, and it includes the barred-olivine texture with an outer rim.** Titles, venues and abstract claims were checked through web search; the figures were **not** viewed, so please look at them yourself. ★ = read first.

| Reference | What the authors report producing |
|---|---|
| Nelson, Blander, Skaggs & Keil (1972), "Use of a CO₂ laser to prepare chondrule-like spherules…", _Earth Planet. Sci. Lett._ 14. [doi](https://doi.org/10.1016/0012-821X(72)90133-1) | Chondrule-like spherules from laser-melted, free-falling droplets (enstatite, forsterite and other mixtures) |
| Tsuchiyama, Nagahara & Kushiro (1980), "Experimental reproduction of textures of chondrules", _Earth Planet. Sci. Lett._ 48. [doi](https://doi.org/10.1016/0012-821X(80)90178-8) | Chondrule textures from melts of three compositions cooled at 1 atm |
| Lofgren & Russell (1986), _Geochim. Cosmochim. Acta_ 50. [doi](https://doi.org/10.1016/0016-7037(86)90133-X) | Porphyritic and radial pyroxene textures |
| Lofgren (1989), _Geochim. Cosmochim. Acta_ 53. [record](https://www.osti.gov/biblio/5023190) | "The full range" of porphyritic olivine textures, compared with natural ones |
| Lofgren & Lanier (1990), _Geochim. Cosmochim. Acta_ 54. [doi](https://doi.org/10.1016/0016-7037(90)90303-3) | Barred-olivine textures |
| Tsukamoto, Li, Kobatake & Maki (2001), _J. Jpn. Soc. Microgravity Appl._ 18(3), 190 (in Japanese). [J-STAGE](https://www.jstage.jst.go.jp/article/jasma/18/3/18_190/_article/-char/ja/) | ★ Rim-plus-bar double structure from a levitated droplet, with a figure |
| Tsuchiyama, Osada, Nakano & Uesugi (2004), "Experimental reproduction of classic barred olivine chondrules", _Geochim. Cosmochim. Acta_ 68. [doi](https://doi.org/10.1016/S0016-7037%2803%2900448-4) | ★ **Classic barred olivine with an olivine rim**, including the crystallographic orientation of the bars |
| Nagashima et al. (2006), "Reproduction of chondrules from levitated, hypercooled melts", _J. Cryst. Growth_ 293. [doi](https://doi.org/10.1016/j.jcrysgro.2006.01.064) | Radial texture of enstatite chondrules, without a container |
| Koch et al. (2021), "Formation of chondrule analogs aboard the International Space Station", _Meteorit. Planet. Sci._ [doi](https://doi.org/10.1111/maps.13731) | Melt spherules made by arc discharge in microgravity |
| Hewins, Connolly, Lofgren & Libourel (2005), "Experimental constraints on chondrule formation", _ASP Conf. Ser._ 341, 286. [ADS](https://adsabs.harvard.edu/pdf/2005ASPC..341..286H) | ★ Illustrated review; the best single starting point |
| Fouqué & Michel-Lévy (1882), _Synthèse des minéraux et des roches_. [archive.org](https://archive.org/details/synthsedesminra01lvgoog) | 19th-century fusion synthesis of a meteorite texture (plates not inspected) |

**What this changes.** Test one and Test four in the Introduction said no photographs existed. Both are now scoped. More seriously, the image Test one challenges readers to reproduce (NWA 5930, Image 7) shows a rim around parallel olivine bars with dark material between them. My reading is that this is a **barred-olivine chondrule**, the texture Tsuchiyama et al. (2004) report reproducing. Also, its transverse lines run roughly parallel to one another, at right angles to the bars, not radially toward the dark patch as Structure A describes. This is one plane-light image at web resolution; session 2 examines the rest.

## Session log

### Session 1

| Item | Status | Where in `full-text-english.md` |
|---|---|---|
| A-3 | Applied: universal scoped, experiments cited, lead image linked | Introduction, Test one |
| A-4 | Applied: universal scoped, parent-body heating stated | Introduction, Test four |
| "Frequently raised Criticisms." | First draft, 12 objections, written in your voice | After "The Additional Evidence"; TOC entries; one pointer sentence in the Introduction |
| Structure A | TODO only; the description is unchanged until session 2 | Structure A |

Not covered by any check here: the linked papers' figures (not viewed) and a petrologist's opinion.

### Your response on Image 7, and follow-up checks

**What you reported,** having bought and read Tsuchiyama et al. (2004): its figures resemble NWA 533 Images 1–3, NWA 5426 Image 1 and small patches of some inclusions (e.g. in Barratta), but not NWA 5930 Image 7. You read the patches as local melting and recrystallization, and forms like Image 7 as organisms replaced by minerals.

**Correction to the list above:** Tsuchiyama et al. reproduce **only barred olivine**, one chondrule type and a small minority of chondrules. Other forms not resembling it is expected. Porphyritic and radial types have their own experiments (Lofgren & Russell 1986; Lofgren 1989; Nagashima et al. 2006).

**Checks on your store images** (the AI's reading, web resolution):

- **Correction:** an earlier version of these notes called [Image 9](https://flic.kr/p/2ja87u3) the cross-polarized view. You report that it was taken in mostly visible light, with the polarizers only about 10–20° toward crossed. Its blue and red-orange colors are withdrawn as evidence.
- The fully crossed view is [XPL HDR](https://flic.kr/p/2hAuX5U). In your crop and the store copy, the rim and bars of the Image 7 object show the same grey (warmer toward the upper right, rim and bars alike), with black between the bars. That is how one crystal behaves, as in barred olivine. Grey rather than bright color can occur where olivine is cut at certain angles; low-calcium pyroxene also looks grey. One stage angle cannot tell these apart.
- [Image 19](https://flic.kr/p/2ja9pff), same stone, shows two more rimmed, barred objects. In the XPL HDR mosaic, the areas where their bars run in different directions also differ in color or go dark, as separate crystals would.
- Image 13 (close-up of another such object): the transverse lines are parallel to one another, not radial.
- On replacement: olivine does not grow from water at the low temperatures that preserve fossil shapes. If these bars are olivine, as they appear to be, they crystallized hot.

**Verdict unchanged** for Image 7: a standard barred crystal texture accounts for it. **What would change it:** a wall or outline that runs straight across areas of different color in cross-polarized light.

The zoomable gallery on `cdn.solaranamnesis.com` does not resolve from the AI's environment. Cropped screenshots pasted into the chat work.

### Your point on silica skeletons and melting

**What you reported:** siliceous skeletons such as diatom frustules have been seen to survive some cooler lavas, and Kirkpatrick showed that they can survive very high temperatures.

**Applied** to "The forms sit inside bodies that were once molten", with these limits:

- Kirkpatrick's furnace tests used a radiolarian earth, not diatoms. The run that kept identifiable radiolaria was cooled just as it reached melting.
- Fine pores of diatom frustules survive firing to about 950° C and collapse above about 1100° C ([2021 study](https://doi.org/10.1111/jace.17611); no melt was in contact).
- I found no published report of diatoms surviving inside a lava. Van Eaton et al. (2013), _Geology_ 41, found them in volcanic ash from an eruption through a lake.
- Barred olivine implies essentially complete melting, so the point does little for the Image 7 object.

Also fixed in the Kirkpatrick entry: 1600° C is the melting point he gives for silica, not a temperature just above it. This closes that part of the open Kirkpatrick item under "Not yet applied" in `EDITORIAL-NOTES.md`. The new sources in this section were checked through web search results only; the papers themselves were not opened.

**Follow-up.** You found no report of diatoms inside lava either, so the manuscript now says that none is known to me. You pointed to a [dino-world.com page](https://dino-world.com/how-fossils-form-inside-lava-flows-4-33035/) about fossils in lava. It does not load from here. The passage you quoted speaks of chemical fossils; the abstract I found for Peckmann et al. (2008) reports mineralized filaments in vesicles. The manuscript cites the research itself rather than the web page. These organisms moved into rock that had already cooled, so they support a late-arrival reading, not survival through a melt.

### Session 2

| Item | Status | Where in `full-text-english.md` |
|---|---|---|
| Image analysis, Structures A, B, E, H | Read. A, B and H: a standard chondrule texture accounts for the photographs. E: partly | Appendix, "Image Analysis of Structures A to H."; TOC; pointer under the Structures heading |
| Structures C, D, F, G | Not assessed: album links only, or the cited image is missing | Same section |
| Structure E curvature argument | TODO added; your sentence is unchanged | Structure E |

**How views were paired.** Objects were located in the XPL HDR mosaics by image matching and each match used was checked by eye. NWA 5930 Images 1, 2, 4 and 12 could not be placed reliably; they belong to session 3.

**Bottom line.** Nothing read so far requires an explanation outside the standard chondrule textures. The one loose end is Structure E: its blue color, which wider photographs of the same body show as grey, and its unidentified mineral. This counts against the descriptions as they stand, but does not prove that no body is a replaced organism.

**Missing from the store:** `2pxtymZ` (transverse structures, A and B), `2mFYo3w` (Structure G annotated; session 1 did not list it) and `2oFDYmE` (NWA 7859 annotated, session 3).

**Possible photographs for C and D** (not assessed; please confirm or replace):

- C: Saratov [Image 11](https://flic.kr/p/2jebowU), nested rings.
- D: Saratov [Image 8](https://flic.kr/p/2fwwu7g), opaque patches around the margin.

The two new sources for Structure E (radial pyroxene experiments; spherulite review) were checked through web search results only.

### Session 3

| Item | Status | Where in `full-text-english.md` |
|---|---|---|
| Census of six observed falls | Done | Appendix, "A count at fixed points." |
| Carbonaceous, non-carbonaceous and Appendix photographs | Read: 31 close-ups and 32 section views | Appendix, "Image Analysis of Carbonaceous, Non-Carbonaceous and Appendix Stones."; TOC; pointers under the two lists |
| "Frequently raised Criticisms." | Count added; a wrong optical claim corrected (below) | "These are chondrules"; "terrestrial contamination" |
| NWA 7302 class | TODO only; not moved | Northwest Africa 7302 |

#### Reply to your objection

- You are right that "chondrule" says nothing about origin, and that one experiment reproduces one type. By "texture" the census means the arrangement of crystals and glass inside a body, not its outline; porphyritic and radial textures have their own experiments.
- On the other 90%: the count does not bear that out. Of 56 inclusion points, 31 matched a standard component, 2 matched none and 23 could not be judged. Standard does not mean only the chondrule types: it includes refractory inclusions, single crystals and metal.
- The count cannot say that no body is a fossil, and it was read by the side that argued against you. Please recheck any point.

**Correction to "Frequently raised Criticisms."** Session 1 wrote that something landing on a slide answers polarized light differently from the mineral beneath it. That is wrong for opal (diatoms), glass and air bubbles. It matters here: [Calama 005 Image 14](https://flic.kr/p/RBKqeb) holds a form with the outline of a pennate diatom.

#### Census results

The first attempt at this session stopped on an unanswered approval prompt. The codes below are the ones it recorded, taken from its log; the point numbers were checked against the seed (180 of 180 match).

| Stone | Kept | P | B | R | C | G | A | F | O | M | N | U | Dropped |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Allende | 25 | 1 | 0 | 0 | 0 | 1 | 2 | 0 | 0 | 18 | 1 | 2 | 5 |
| Murchison | 20 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 18 | 0 | 1 | 10 |
| Moss | 30 | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 22 | 0 | 2 | 0 |
| Kainsaz | 29 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 23 | 0 | 5 | 1 |
| Saratov | 22 | 7 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 7 | 0 | 6 | 8 |
| Knyahinya | 18 | 0 | 1 | 3 | 0 | 1 | 0 | 3 | 2 | 0 | 1 | 7 | 12 |
| **All** | **144** | **12** | **1** | **3** | **0** | **4** | **2** | **7** | **2** | **88** | **2** | **23** | **36** |

Photographs used (plane, cross-polarized): Allende [1](https://flic.kr/p/2hWhixp), [2](https://flic.kr/p/2hWgg1M); Murchison [1](https://flic.kr/p/2hwbc92), [2](https://flic.kr/p/2hwbc4n); Moss [1](https://flic.kr/p/2hLHeTK), [2](https://flic.kr/p/2hLExoH); Kainsaz [1](https://flic.kr/p/2hQ4sqX), [2](https://flic.kr/p/2hPZS6G); Saratov [1](https://flic.kr/p/2hGxqrp), [2](https://flic.kr/p/2hGB8ar); Knyahinya [1](https://flic.kr/p/2hnmLBo), [2](https://flic.kr/p/2hnnvVJ).

Every point, as column.row, number and code (X = dropped):

- **Allende:** 1.1 #163 X, 1.2 #073 M, 1.3 #156 A, 1.4 #108 U, 1.5 #072 X, 2.1 #013 M, 2.2 #136 M, 2.3 #021 M, 2.4 #017 M, 2.5 #033 X, 3.1 #012 U, 3.2 #043 M, 3.3 #035 P, 3.4 #099 M, 3.5 #027 M, 4.1 #091 M, 4.2 #104 G, 4.3 #039 A, 4.4 #094 M, 4.5 #146 M, 5.1 #161 M, 5.2 #002 M, 5.3 #144 N, 5.4 #131 M, 5.5 #018 M, 6.1 #158 X, 6.2 #175 X, 6.3 #057 M, 6.4 #160 M, 6.5 #128 M
- **Murchison:** 1.1 #180 X, 1.2 #059 X, 1.3 #085 X, 1.4 #116 M, 1.5 #074 X, 2.1 #056 M, 2.2 #138 M, 2.3 #075 M, 2.4 #025 M, 2.5 #082 X, 3.1 #028 M, 3.2 #014 M, 3.3 #055 M, 3.4 #032 M, 3.5 #048 M, 4.1 #047 M, 4.2 #067 M, 4.3 #003 M, 4.4 #044 M, 4.5 #061 U, 5.1 #119 X, 5.2 #083 M, 5.3 #060 M, 5.4 #153 M, 5.5 #127 X, 6.1 #077 X, 6.2 #042 F, 6.3 #174 X, 6.4 #089 M, 6.5 #026 X
- **Moss:** 1.1 #095 M, 1.2 #164 G, 1.3 #120 M, 1.4 #051 M, 1.5 #151 M, 2.1 #111 M, 2.2 #110 M, 2.3 #117 U, 2.4 #011 M, 2.5 #086 M, 3.1 #081 M, 3.2 #084 M, 3.3 #113 P, 3.4 #159 M, 3.5 #141 M, 4.1 #066 M, 4.2 #122 M, 4.3 #058 M, 4.4 #046 M, 4.5 #137 M, 5.1 #154 M, 5.2 #179 G, 5.3 #078 M, 5.4 #040 M, 5.5 #062 P, 6.1 #100 P, 6.2 #088 M, 6.3 #145 U, 6.4 #070 P, 6.5 #150 M
- **Kainsaz:** 1.1 #102 M, 1.2 #149 M, 1.3 #079 U, 1.4 #134 U, 1.5 #135 X, 2.1 #016 M, 2.2 #148 M, 2.3 #063 F, 2.4 #105 M, 2.5 #038 M, 3.1 #069 M, 3.2 #152 U, 3.3 #130 M, 3.4 #109 M, 3.5 #001 M, 4.1 #049 M, 4.2 #004 M, 4.3 #170 M, 4.4 #132 M, 4.5 #101 M, 5.1 #123 M, 5.2 #093 M, 5.3 #165 M, 5.4 #029 M, 5.5 #045 M, 6.1 #157 M, 6.2 #064 U, 6.3 #139 M, 6.4 #133 M, 6.5 #068 U
- **Saratov:** 1.1 #019 X, 1.2 #022 X, 1.3 #006 P, 1.4 #008 M, 1.5 #050 X, 2.1 #167 P, 2.2 #096 U, 2.3 #129 U, 2.4 #178 P, 2.5 #125 X, 3.1 #037 P, 3.2 #177 M, 3.3 #031 P, 3.4 #053 M, 3.5 #087 X, 4.1 #103 P, 4.2 #097 M, 4.3 #142 M, 4.4 #118 U, 4.5 #107 F, 5.1 #168 X, 5.2 #015 U, 5.3 #171 U, 5.4 #005 M, 5.5 #036 P, 6.1 #071 X, 6.2 #169 X, 6.3 #124 F, 6.4 #098 U, 6.5 #023 M
- **Knyahinya:** 1.1 #166 X, 1.2 #010 X, 1.3 #114 X, 1.4 #173 O, 1.5 #080 X, 2.1 #054 X, 2.2 #065 X, 2.3 #162 U, 2.4 #140 F, 2.5 #172 X, 3.1 #052 B, 3.2 #076 G, 3.3 #030 U, 3.4 #112 N, 3.5 #121 X, 4.1 #176 R, 4.2 #155 R, 4.3 #024 U, 4.4 #115 U, 4.5 #020 X, 5.1 #143 X, 5.2 #106 O, 5.3 #090 F, 5.4 #009 F, 5.5 #034 U, 6.1 #126 X, 6.2 #147 R, 6.3 #092 U, 6.4 #007 U, 6.5 #041 X

**Departures from the rule.** Tighter squares (48 and 112 pixels) were also used to see what lay under a point. Bodies under about 30 pixels were marked U, a cut-off the rule did not set. Points were mixed and numbered at random, but a stone can often be recognized by its look, so the reading was not truly blind.

**Second look.** After the recovery, the 24 points coded P, B, R, G, A or N were viewed again at 160 pixels by the same model with the codes known. Most held. Doubts: #31 may be radial or a single crystal; #35 and #103 may be too small or dim; #37 may be G rather than P; #112 may be a crystal and #144 an aggregate. The recorded codes are unchanged.

**Not in the store:** the annotated NWA 7859 image (`2oFDYmE`), as before.

### Session 4

| Item | Status | Change in `full-text-english.md` |
|---|---|---|
| A-1 | Applied | The Introduction now says what the Hoover assessment says about nitrogen |
| A-2 | Applied, note corrected | The Introduction now uses the Berzelius entry's wording. The original is Swedish (_organiska kroppars tillvaro_, "existence of organic bodies"), so that entry was already faithful; only "organic life" was wrong |
| A-5 | Applied | A is from carbonaceous stones only; B and F from both; **C, D, E, G and H from ordinary chondrites only** |
| A-6, A-7 | Applied, partly | New [table of specimens](full-text-english.md#specimens-class-and-fall-or-find); heat conclusion in the Summary scoped. Weathering grade, shock stage and supplier still needed |
| A-8, Q-2 | Partly | Preservation objection named; no sizes are available |
| A-9 | Applied lightly | One paragraph separates description from interpretation; softened D (iron), E (curvature), F (chambers), G (preservation). Your descriptions were not restructured |
| A-10 | Applied | Summary conclusion 6 scoped; list of non-living explanations under "Shape alone proves nothing." |
| A-11 | Partly (session 3) | A full census needs a petrologist |
| A-12 | Applied | Stones counted per Structure; E, G and H are single stones, all finds |
| A-13, A-14 | Applied | Hoover 2020 register and 2011 reception; ALH84001 "contested", with McKay et al. 1996 |
| A-15 | Applied | Promise of side-by-side panels narrowed; pointer to an unwritten chapter replaced with the Montauban facts |
| A-16 | Applied | "Fossils are well preserved" made conditional; NWA 7171 TODO |
| Q-1 | Drafted from your descriptions | New paragraph after Test three; please confirm |
| Not in the plan | Applied | The Introduction still said polarized light exposes bench contaminants; glass, bubbles and opal are now excepted |

**Worth your attention**

- The Summary accepts Vogt's reading of composition for ordinary chondrites, and five of your eight Structures are only there.
- **Aba Panu** is an observed fall of type L3, your least-heated ordinary fall and a good test of the ordinary-chondrite claim. Its photographs are in your store and were not read. Borkut is also a fall.

**Sources and limits.** Classes: labels on your store's gigapixel page, then [NASA's Meteorite Landings data](https://github.com/rfordatascience/tidytuesday/tree/main/data/2019/2019-06-11). The Meteoritical Bulletin does not resolve from here. Aba Panu's fall year and the NWA 11344 type come from web search results. Nine stones have a group only, from your store's folders. X-2 (broken TOC anchor) needs nothing: all internal links resolve. (This was wrong; fixed in Session 5.)

### Session 5

| Item | Status | Change in `full-text-english.md` |
|---|---|---|
| T-table | Applied | The remaining rows. "psuedomorphs" is left as written, with a TODO |
| X-2 | Applied | The TOC link to Hahn 1880 was still broken |
| G-7 to G-11 | Applied | Bokkeveld, Knyahinya, Mighei, Widmanstätten, Polycystina, _Comptes rendus_, Karl Wilhelm von Gümbel. "Kelvin" now appears only at the first mention of Thomson and inside a quotation |
| D-2, D-3, D-10, D-13, D-22, D-23 | Applied | Section counts attributed; Alais 1806 and 670 mg; Roscoe's figures are ratios; [_sic_]; "more than tenfold" |
| D-9 | Reworded, TODO | The text said Widmanstätten patterns cannot be made artificially. Laboratory alloys have produced them on a fine scale ([Goldstein and Doan, 1972](https://doi.org/10.1016/0016-7037(72)90120-2); checked through web search only) |
| D-6, D-7, D-8, D-16, D-17 | Checked against the sources | Rzehak has _succès de rires unanimes_; 27.41 % is Gümbel's own report of Smith; Mohr's item 6 matches; Mohr spells "Tolucca"; Zöllner answered Thomson, not the reverse |
| X-1 | Applied | Three references to an unwritten "reception history" removed |
| X-3, Q-8 | Applied, please confirm | "book" in the front matter and Introduction, "the present work" in the entries |
| C-9 | Applied | Album links uniform; Julesburg no longer repeats Knyahinya word for word; the Moorabie sentence is marked as your reading, with a TODO |
| Carried-over typos | Applied | Unbalanced "Feldspat (?)" parenthesis; "aluminum" |

**Errors found while checking sources (on none of the lists; please read)**

- Mohr tested **twelve** irons, not thirteen. Pultusk is a stone.
- Mohr's footnote lists **nineteen** specimens besides Parnallee, not fourteen.
- In the Flight entry, "moss-grown fragments" and "not unscientific" are from Thomson's **1871** Edinburgh address, not the 1877 Plymouth meeting.
- The Orgueil dossier calls Triger "M.", not "abbé".

Only a few entries were opened against their sources, and they yielded these. Session 6 should read the others.

**In no session's scope; suggested for Session 6:** deep links for the six links that point to a repository root (G-3); one front-matter sentence saying whose the translations are (G-4); a count for Weinland's genera (V-19). Yours to decide: the Arrhenius heading (the 1908 English title over the 1906 Swedish edition) and the Flammarion and Rose heading years.

**Checks:** all 351 internal links resolve and all 48 Summary quotations match (checked by script).

### Session 6

Four AI readers checked the Literature entries: 1803–1916 against your transcriptions, 1961–2020 against web-search excerpts only. About 140 errors and misquotations are corrected in commit `25ff389`. I spot-checked the riskier ones; the rest rest on the readers' source quotations, so **please read the diff**.

**Changes that affect the argument** (the Summary is updated where it repeated them):

- Berzelius: his verdict on life was a cautious "no", not agnosticism.
- Chladni: he does not say that heating was superficial; he says it was uneven.
- Fitch et al. 1962: they did test the light fraction and read its spheres as sulfur and hydrocarbon droplets. The paragraph saying they never did is replaced.
- VanLandingham: Claus and Nagy had already run non-carbonaceous controls, so his is not the first.
- Flight: seven falls and three finds, not nine falls.
- Karsten was Hahn's friend, not independent of him.
- Also: Palik was a woman; the Mighei mass is 7.948 kg, not 7,948 kg; Structure E's Vogt figure shows a living coral.

Also done: deep links (G-3); a translation sentence with a TODO (G-4); TODOs on the fusion-crust thickness (V-36), two names not found in Hahn, and Gümbel's crust figure; one cross-reference in "Frequently raised Criticisms". V-19: Weinland's sixteen genera are confirmed. The other outside citations in the Criticisms were checked through web search and hold.

**Not checked:** the Orgueil dossier, Daubrée's _Complément_, Richter and most of Haidinger; the content of Arrhenius and Kirkpatrick; most of both VanLandingham papers, Pflug, Wickramasinghe 2013 and Hoover 2020; the Claus and Nagy counts (D-11).

**Reported but left as written** (smaller imprecisions, your choice):

- "that it really rained stones" (Biot, also in the Summary) renders _il est tombé des pierres_.
- Flight: "participant observer" (he relied partly on a newspaper); "crystalline organic matter" (mostly sulfur); "complete inventory" (some detections are omitted); the Palstercamp conjecture is reported as others'.
- Smith: "true graphites" overstates "much nearer to the graphites"; Roscoe's figures are not called corroboration.
- Helmholtz: "scientific reason" is "scientific procedure" in German. Cohn: "no bigger" is "not much bigger".
- Gümbel 1875: the comparison table is of the same fall, not other falls.
- Hahn: "nineteen falls and one find" (also in the Summary) totals 20, but his list has 19 while his introduction says 20.
- Chladni: the blood-red remark is about the Baffin snow, not the older falls.

**Still yours to decide:** the Arrhenius heading (1908 English title over the 1906 Swedish edition) and the Flammarion and Rose heading years.

### Figures

The figures made while reading the photographs in sessions 1–3 are in [`ai-content/`](ai-content/README.md), rebuilt from each session's logged image code. The Appendix of `full-text-english.md` lists them under "Supplementary Figures." as Figures 1–64.

## Questions for you

1. Given that the XPL HDR view shows the rim and bars sharing one grey, should Image 7 remain the lead example for Structure A?
2. Which photograph shows the transverse structures aligned radially on the dark patch?
3. Will you add the missing photographs to the store (`2pxtymZ`, `2mFYo3w`, `2oFDYmE`)?
4. Does "Frequently raised Criticisms." concede only what you are prepared to concede?
5. Did the AI pick the right objects for your NWA 3118 example (Structure A) and your blue specimen (Structure E)?
6. How were NWA 2892 Images 3–7 lit? Can you photograph that body close up with the polarizers fully crossed?
7. Which photographs show Structures C, D and F? Are the two Saratov candidates above right?
8. Can you focus through the diatom-like form in Calama 005 Image 14, and have it analyzed (Raman or electron microscope)? Is it on the crystal or inside it?
9. Can you photograph the rosettes in Kainsaz Image 43 at higher magnification, or have their composition measured?
10. Is NWA 7302 a CK chondrite, as its store folder says? If so, should it move to the carbonaceous list?
11. Is the paragraph after Test three right about each form's optics (Q-1)? For NWA 2892, which boundaries do you mean?
12. Which group carries your main claim, carbonaceous or ordinary chondrites (Q-4)?
13. Will you add side-by-side panels with sponges and larvae, or keep the narrower promise in "What Follows."?
14. The Widmanstätten aside in the Mohr Assessment: keep it as reworded, or cut it?
15. Moorabie: do you mean that chondrules are fossils, or that they are not but are mistaken for them?
16. Northwest Africa 8773: is "psuedomorphs" meant to be "pseudopods"?
17. "Book" or "paper" (Q-8)? The text now says "book", as your Introduction did; your editorial response calls it a paper.

TODO comments in the manuscript also ask about blinded classification (Q-10), origin scenario (Q-5), sizes (Q-2, Q-7) and provenance (Q-6). Archiving (Q-9) is covered below.

## A note on archiving

You wrote that the recommended platforms require giving up your license. Zenodo lets the depositor [choose the license](https://help.zenodo.org/docs/deposit/describe-records/licenses/) from the SPDX list, which includes the CC BY-NC-ND 4.0 you already use. It is your decision; nothing in this plan depends on it.
