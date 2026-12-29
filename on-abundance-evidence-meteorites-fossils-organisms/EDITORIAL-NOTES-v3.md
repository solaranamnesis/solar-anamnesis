# Editorial Notes, v3

*Response to `EDITORIAL-RESPONSE.md`. Work is split into sessions of about 30 minutes and tracked in one pull request. Findings and IDs (`A-`, `Q-`, `T-`, `V-` …) refer to `EDITORIAL-NOTES.md`. Questions only you can answer are HTML comments in the manuscript that start `<!-- TODO(author):`.*

## Plan

| # | Session | Scope | Status |
|---|---|---|---|
| 1 | Setup and the first objections | This plan and PR; photograph access; literature on synthetic chondrules; A-3 and A-4; first draft of "Frequently raised Criticisms." | **done** |
| 2 | Image analysis I | Structures A–H: every cited photograph, with plane/cross-polarized pairs where they exist; new Appendix section | **done** |
| 3 | Image analysis II | Carbonaceous, non-carbonaceous and Appendix stones; fold the results back into "Frequently raised Criticisms." | pending |
| 4 | Argument calibration | A-1, A-2, A-5 to A-16; the optical-behaviour statement at Test three (Q-1); specimen table (class, fall or find) | pending |
| 5 | Mechanical and consistency fixes | T-table, G-7 to G-11, D-items, broken TOC anchor (X-2), self-reference (X-3), C-9 | pending |
| 6 | Source check and close-out | V-items against your transcription repositories; final pass over the criticisms and Appendix | pending |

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

## Questions for you

1. Given that the XPL HDR view shows the rim and bars sharing one grey, should Image 7 remain the lead example for Structure A?
2. Which photograph shows the transverse structures aligned radially on the dark patch?
3. Will you add the missing photographs to the store (`2pxtymZ`, `2mFYo3w`, `2oFDYmE`)?
4. Does "Frequently raised Criticisms." concede only what you are prepared to concede?
5. Did the AI pick the right objects for your NWA 3118 example (Structure A) and your blue specimen (Structure E)?
6. How were NWA 2892 Images 3–7 lit? Can you photograph that body close up with the polarizers fully crossed?
7. Which photographs show Structures C, D and F? Are the two Saratov candidates above right?

TODO comments in the manuscript also ask about blinded classification (Q-10), origin scenario (Q-5), sizes (Q-2, Q-7) and provenance (Q-6). The rest (Q-1, Q-4, Q-8, Q-9) are added as later sessions reach them.

## A note on archiving

You wrote that the recommended platforms require giving up your license. Zenodo lets the depositor [choose the license](https://help.zenodo.org/docs/deposit/describe-records/licenses/) from the SPDX list, which includes the CC BY-NC-ND 4.0 you already use. It is your decision; nothing in this plan depends on it.
