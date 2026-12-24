# Editorial Findings and Recommendations

*Pass 1 findings (§§0–10), each with its Pass 2 disposition; Pass 2 additions (§11); carried-forward notes (last part).*

**Manuscript:** *On the abundant Evidence that some Meteorites contain Fossils of Organisms, with Additional Evidence presented.*
**Author:** Solar Anamnesis
**Prepared for:** the author, and whoever performs the next text-edit pass. Pass 1 was addressed to a "Pass 2 text-edit model"; the second pass turned into an update of these notes, so the text edit is now **Pass 3**. **Pass 2 made no edits to the manuscript.**
**Prepared from:** Pass 1: `pasted-content-2026-12-24T04-47-36.txt` (32 sections, ~152k tokens), a chunked paste of the manuscript. Pass 2: `full-text-english.md` itself at commit `8096d25` (2,517 lines). **Line numbers (`L123`) in Pass 2 text are for that commit; after any edit, search for the quoted string instead.**
**Editorial stance:** proponent of the manuscript's thesis. This pass protects the evidentiary and historical load-bearing content, resolves or routes inconsistencies, and flags what must *not* be flattened. It is **not** a neutrality pass on the science. Where the manuscript hedges, the hedge is an asset and must survive. Pass 2 adds one working rule: *adopt the opposition's own standards of evidence, and meet them in the open.* A proponent who names the objection first, and shows the test that answers it, is harder to dismiss than one who is silent.

---

## Pass 2 at a glance

**What Pass 2 did.** Re-checked every Pass 1 item against the repository text (a **Pass 2 disposition** table now heads §§1–5, 7 and 8); corrected Pass 1 where it was wrong; verified what could be verified without touching the manuscript; and added §11 (argument-level findings, cross-reference findings, tests, a specimen table and a verified bibliography).

**What could and could not be checked.**
- *Read in full by the editor:* the Introduction, the closing Summary, "The Additional Evidence", the Appendix, and the Claus & Nagy, Hoover 2011, Wickramasinghe 2013 and Hoover 2020 entries.
- *Checked by script across the whole manuscript:* headings, all 314 TOC anchors, Summary quotations (48), GitHub link targets (29 distinct), spelling variants, forward references, time-span arithmetic, every Pass 1 typo string.
- *Checked against the author's own transcriptions of the primary sources* (public repos in the `solaranamnesis` account): numerals and phrases for Wöhler, the Orgueil dossier, Daubrée's *Complément*, Haidinger, W. Thomson 1871, Cohn, Mohr, J. L. Smith, A. Thomson, Flight, Berzelius, Biot, Gümbel 1875 and 1878; Weinland 1882 (genus names, slide and fall counts, calice sizes); Hahn 1880 (title page). Results are in §8 and §11.8.
- *Checked on the web* (search-result excerpts only; direct fetching was blocked): the items marked ✔ in §11.6 and §11.7.
- *Not done:* a line-by-line audit of the Literature entries from Biot to Pflug (the delegated readers either hit a usage limit or had not reported when this pass closed), so V-items that need page-level source reading stay **UNVERIFIED**; the 128 Flickr links were not tested; no photograph was examined. Section 8 lists where each source lives, so the check can be run in one sitting.

**Corrections to Pass 1 (read before applying anything).**
1. **C-1 to C-7 and G-2 are artifacts of the 32-section paste.** The repository text has no truncated section and no `=== Section n ===` markers (every heading has body text; all 44 "Assessment" headings have bodies). Closed. C-8 and C-9 stand.
2. **G-3 was wrong:** the `github.com/solaranamnesis/...` links are not placeholders. All 29 distinct targets (repositories, files, directories) resolve (GitHub API, 2026-12-24). V-1 is closed for GitHub; one *TOC* anchor is broken (X-2).
3. **G-5 is moot:** the manuscript contains **no** em-dash characters (U+2014) and uses ` --- ` 1,194 times.
4. **Three T-table rows were wrong or inexact** (§5): "the meteorite rock matrix" is a verbatim Hoover quotation (do not edit); "occasionally inclusion" is actually "occasionaly inclusion"; "Der Meteorit (Chondrit)" would *introduce* an error (Hahn's own title page reads "Die Meteorit (Chondrit) und ihre Organismen").
5. **D-12, D-14, D-15 and D-18 are closed** (text already reads "Deflandre, 1942"; the manuscript's "probable in the highest degree" and "Hartley (1872)" match the sources; "the Iowa lecture of 1875 treated above" points to the right entry); **D-19 and D-20 are already satisfied** in the Timofejev entry; **D-22 was mis-stated** (L1778 has an actual slip: Alais is 670 mg, not 470 mg).
6. The carried-forward notes (last part) pointed to things that no longer exist ("see Q6", a Wainwright DOI, a "modern works" scaffold) or were left empty ("Typographic conventions"); updated there.

**Priorities for the next text-edit pass, by consequence for credibility** (details in §11):
1. **A-1** — the Introduction (L358) says low nitrogen shows the forms are "extremely ancient"; the book's own Hoover 2011 Assessment (L2040) says that argument cannot separate an ancient *terrestrial* contaminant from an indigenous form. Make the Introduction say what the Assessment says.
2. **A-2** — the Introduction's lead quotation of Berzelius (L364) renders *organische Gebilde* as "organic life"; the book's own Berzelius entry (L603) correctly says "organic structures". Use one faithful rendering everywhere.
3. **Q-1 / R-1** — make Test three honest class by class; §11.5 shows what the manuscript already says about each Structure.
4. **A-3, A-4** — two universals ("found claims --- but no photographs", L386; "no one, to my knowledge, has ever produced...", L392) invite a one-citation rebuttal; scope them.
5. **A-5 to A-7** — say which docket each Structure belongs to (carbonaceous vs. ordinary), show fall/find/petrologic type/weathering for every stone (of the five ordinary chondrites checked, the three type-3 stones are finds and the two falls are types 4 and 5; the carbonaceous falls (Allende, Murchison, Moss, Kainsaz) are low-grade stones, which is the best news in the table), and state the thermal ceiling per class.
6. **X-1 / C-8** — resolve the forward references to chapters that do not exist, and add the verified Orgueil-contamination facts (§11.7).
7. Apply the verified mechanical fixes (§5, X-2 to X-5).

---

## 0. How to use this document

1. Each finding has an ID (`G-`, `Q-`, `C-`, `D-`, `T-`, `V-`, `R-`; Pass 2 adds `A-`, `X-`, `E-`). Work through them; do not merge IDs.
2. Types:
   - **G** — global / mechanical edit.
   - **Q** — editorial query that must be answered or explicitly deferred in the text.
   - **C** — continuity / truncation check.
   - **D** — discrepancy to reconcile or attribute (never silently harmonise).
   - **T** — typographical or mechanical correction.
   - **V** — verification against an external source before publication.
   - **R** — rhetorical recommendation (tone, polemic, framing).
   - **A** *(Pass 2)* — argument calibration: a claim, an omission or a tension that a hostile reader would use.
   - **X** *(Pass 2)* — cross-reference or consistency finding.
   - **E** *(Pass 2)* — evidence standard or test for "The Additional Evidence".
3. **Pass 2 status words:** **OPEN** (still present; apply or decide) · **CLOSED** (resolved or moot) · **ARTIFACT** (caused by the 32-section paste; not in the repository text) · **CORRECTED** (Pass 1 was inaccurate; follow the Pass 2 instruction) · **DONE** (already applied) · **VERIFIED / UNVERIFIED** (against a source; ✔ = verified in Pass 2, ○ = not verified). Where a Pass 1 item and its Pass 2 disposition disagree, **the disposition wins**.
4. ~~**Do not invent continuations** of truncated passages (see §3). Insert a placeholder token `<!-- CONTINUITY CHECK: … -->` instead.~~ **Pass 2:** no truncation exists in the repository text (§3), so no placeholder is needed. Still do not invent text for anything that is genuinely missing.
5. **Do not delete or weaken caveats.** Where this document says "protect," the passage must survive the edit cycle intact, including its hedges.
6. Return a short disposition table at the end of the text-edit pass: ID → applied / not applied / needs author.

---

## 1. Global mechanical findings

**Pass 2 disposition (read first).**

| ID | Status | Evidence and action |
|---|---|---|
| G-1 | CLOSED | 0 `[-…-]` and 0 `[+…+]` markers in the manuscript. Nothing to do. |
| G-2 | ARTIFACT | No `=== Section n ===` markers in the repository text; the "32 sections" were a paste artifact. Do not renumber anything. §11.1 maps Pass 1 `§n` references to manuscript lines. |
| G-3 | CORRECTED | The links are **not** placeholders. All 29 distinct `github.com/solaranamnesis/...` targets resolve (repos, files and directories; GitHub API, 2026-12-24); the full-text transcriptions they point to exist and are public. Remaining work: (a) six links point to a repository **root** (`David-Friedrich-Weinland`, `Hermann-Karsten`, `Karl-Christoph-Vogt`, `Karl-Wilhelm-von-Gumbel`, `randolph-kirkpatrick`, `svante-august-arrhenius`) while the rest point to the exact file; deep-link where one text exists (e.g. Weinland 1882: `Uber-die-in-Meteoriten-entdeckten-Tierreste/full-text-english.md`, which exists); (b) the 128 `flic.kr` links were **not** tested (no outbound access from the sandbox): check them in a browser; they are guest-pass links and may expire (see the Figures notes). |
| G-4 | OPEN (partly done) | "Working translation" flags exist for Rose (L651, 665), Arrhenius (L1411) and Timofejev (L1710, 1718; "Notes on translation and citation" at L1752, which says the quotations are working translations from a German text that is itself a translation). Everywhere else translations appear as inline glosses with no statement of whose they are. Cheapest global fix: one sentence in the front matter, e.g. *"Quotations from German, French, Swedish and Russian sources appear in the author's working translations unless stated otherwise; the original wording is kept where the argument rests on it."* (author decision). |
| G-5 | CLOSED | 0 em-dash characters (U+2014); 1,194 occurrences of ` --- `. Already consistent. (Do not "normalise" ` --- ` to `—`.) |
| G-6 | DONE | Verified: 0 single-asterisk italics, 0 `***`; bold-italic is written `_**…**_` (11 uses, all taxa in the Timofejev and Van Landingham nomenclature lists); 51 bold spans contain `_italic_` inside, which is legitimate. Applied by the emphasis pass (PR #9). |
| G-7 | OPEN | *Bokkeveldt* L699, 703, 787, 933, 939, 953, 1019 vs *Bokkeveld* L639, 1063, 1065, 1611, 1720, 1898 (none of the seven "Bokkeveldt" sits inside a double-quoted span on its line; check each against its source before keeping it). *Knyahinya* ×46 vs *Knyahynia* L1199, 1203 and *Knyahinia* L787. *Migéi* L210 (TOC), 1712, 1714 (L1728 is inside a quotation: keep) vs *Mighei* ×21. *Tadjera* L911; *Mezo-Madaras* L931 (spellings to confirm in context). Also *Widmanstätten* L939, 1241, 1461 vs *Widmannstätten* L931, 1079, 1097. |
| G-8 | OPEN | *polycistines/Polycistina* L2167, 2203, 2263, 2283 (Additional Evidence) vs *polycystines* L1321, 1323 (Weinland entry). Change to *polycystines/Polycystina* throughout (not inside quotations). |
| G-9 | OPEN | "Sir William Thomson" ×15 (e.g. L85, 89, 90 TOC; 741, 793, 797, 817, 819, 835, 839, 841, 969) vs "Kelvin" ×11 (L741, 815, 841, 969, 973, 983, 995, 1005, 1009, 1039, 1429). Apply the Pass 1 rule (first mention "William Thomson (later Lord Kelvin)", then one form; never inside titles or quotations). |
| G-10 | OPEN | *Compte Rendus* L691 vs *Comptes rendus* L631, 641, 643, 645, 687, 715, 1251. |
| G-11 | OPEN | "Carl von Gümbel" L98, 120 (TOC), 895, 1043 (headings) vs "Karl Wilhelm von Gümbel" L99, 121 (TOC), 899, 1047. If the heading keeps the form used on the source's title page, say so in one footnote. |

- **G-1 — Revision marks.** No `[-deleted-]` or `[+inserted+]` tracked-change markers exist anywhere in the source. Do not hunt for them and do not strip them.
- **G-2 — Page markers.** Citations use `=== Section n ===` (32 sections). There are no `[Page n]` markers in the extract. Pagination work must be done against the PDF; do not renumber sections.
- **G-3 — Links.** Recurring `github.com/solaranamnesis/...` links are placeholders / truncated slugs. Verify every one resolves before the build; do not shorten or "repair" them by guesswork. See **V-1**.
- **G-4 — Blockquotes.** Confirm all blockquotes against the originals. Translations are flagged as the author's working translations only for Timofejev; every other translated quotation needs an explicit "translation" note or a checked source, consistently applied.
- **G-5 — Dashes.** Normalise `---` vs em dash `—` across the manuscript; do not touch `---` used as markdown horizontal rules or YAML, if any.
- **G-6 — Inline formatting.** Normalise nested bold/italics (e.g. `_**…**_`, `**_…_**`) to a single convention. Prefer underscore _ for italics. 
- **G-7 — Meteorite-name spellings.** Standardise globally: *Orgueil*, *Tadjera*, *Mezo-Madaras*, *Cold Bokkeveld* (not "Bokkeveldt"; but keep "Bokkeveldt" **only** inside direct quotations or verbatim titles), *Knyahinya* (choose one of Knyahinya / Knyahynia and apply), *Mighei* (not "Migéi").
- **G-8 — `polycistines` → `polycystines`** globally (Sections 31–32).
- **G-9 — "Sir William Thomson" vs "Kelvin".** Standardise. Recommendation: "William Thomson (later Lord Kelvin)" on first mention, then one consistent form; do not replace inside the titles of quoted papers.
- **G-10 — `Comptes rendus` / `Compte Rendus`.** Standardise to *Comptes rendus* (italics, print style consistent with the manuscript's other journal titles).
- **G-11 — `Carl von Gümbel` vs `Karl Wilhelm von Gümbel`.** Use "Karl Wilhelm von Gümbel" on first mention, short form thereafter; check the German sources' own usage for the lecture citations.

---

## 2. Editorial queries embedded in the text (must be dispositioned)

**Pass 2 disposition (read first).**

| ID | Status | Evidence and action |
|---|---|---|
| Q-1 | OPEN (author decision) | Comment still at L390. The manuscript already answers it for some classes, but scattered across catalogue entries: Structure A is **(a) continuity** (L2161); NWA 2892 (Structures B, D, E) is **(b)** ("The optical boundaries follow the form's own inner structure", L2335); Structure F is (b)-like ("radial spoke-like segmentation", L2191) but is also what radial growth of a single object gives (E-2 proposes the rotation test that separates the two). Structures C, D, E, G, H: nothing stated. Full table in §11.5. |
| Q-2 | OPEN | Comment still at L404. No size is given anywhere for any Structure. A-8 supplies the preservation answer the sentence can use (3-D phosphatized soft-bodied microfossils are documented). |
| Q-3 | CLOSED | Comment retained at L2161, as instructed. The chirality inference occurs nowhere else: L390 correctly says handedness cannot be read from a thin section; L1904, 2038, 2086, 2104 are chemistry. |

*New queries for the author (Pass 2).*

- **Q-4 — Which docket is the book's primary claim?** Carbonaceous stones only (where the organic chemistry is, and where the Summary says the structures are "real"), or ordinary chondrites too? The Summary (L2124) concedes that modern petrography is "vindicating Vogt's mineralogical reading" of chondrules, yet the strongest-worded entries in the Additional Evidence are ordinary chondrites (Saratov "the most fossiliferous", L2305; Structures C–E). See A-5.
- **Q-5 — Where and when did these organisms live?** Parent-body aqueous period, import by panspermia, or ejecta from living worlds? The manuscript never says (the thought experiments at L372 and L412 imply rock blasted off a world; chondrites are primitive accretion products). See A-7. *(This replaces the dangling "see Q6" in the older notes.)*
- **Q-6 — Provenance of the 136 sections.** Dealer (IMCA) or institution; which are observed falls, which finds; weathering grade; thickness; one section or several per stone. See E-3.
- **Q-7 — Sizes.** Measured size range (µm) for each Structure A–H and for the "tiny dark shapes" of L352. See Q-2.
- **Q-8 — "Book" or "paper"?** X-3 counts the usage; one policy is needed.
- **Q-9 — Archive.** Will the photographs and raw frames be deposited (Zenodo/Figshare/OSF)? Flickr guest-pass links (`flic.kr/s/...`) are not permanent.
- **Q-10 — Blinded test.** Are you willing to submit a set of crops, mixed with abiotic and fossil controls, to blinded expert classification? E-6 gives a protocol. A proponent who offers the test first controls how it is framed.

**Pass 1 items (unchanged):**

- **Q-1 — Section 1, "Test three: read the light".** Inline comment asks whether, class by class, the author observes (a) optical *continuity* with the host crystal or (b) optical *boundaries that follow the form's own walls*. The earlier contamination paragraph describes (a). This is a genuine internal tension: (a) supports "the form belongs to the stone" but not "the form was built as a walled chamber"; (b) supports the fossil reading. **Recommendation:** do not delete either paragraph. Rewrite the query as an author-facing note and, if the author can answer, add one sentence per structure class saying which is seen, e.g. "Structures A and E show optical boundaries that follow their own walls; the surrounding olivine is continuous across them." If the author cannot answer, keep the tension explicit rather than papering over it. See also **R-1**.
- **Q-2 — Section 1, sponge larvae.** The comment asks for measured sizes (µm) of the author's forms and of sponge larvae, and for a mapping of meteorite morphotype → larval stage. It also flags the preservation objection (soft-bodied larvae rarely fossilise). **Recommendation:** supply the sizes from the plates if available; where a morphotype cannot yet be matched, say so. Add one sentence naming the preservation objection and stating how the book treats it (mineral replacement, per "What Fossils are made of"). Do not leave the objection unanswered.
- **Q-3 — Section 30, "Structure A".** `<!-- EDITOR: molecular chirality cannot be inferred from extinction in thin section, so that inference was removed. -->` This documents a deliberate removal; it was correct to make it. **Retain as a comment** and do not reinstate the chirality inference. Flag to the author that the same claim, if it occurs elsewhere, should be removed on the same ground.

---

## 3. Continuity and truncation (do not invent)

**Pass 2 disposition (read first).** C-1 to C-6 were caused by the 32-section paste (each "truncation" sits at a paste boundary). Every heading in the repository text has body text, and all 44 "Assessment" headings have bodies. **Insert no `CONTINUITY CHECK` tokens.**

| ID | Status | Evidence and action |
|---|---|---|
| C-1 | ARTIFACT | No Assessment lacks a body. Nothing to insert. |
| C-2 | ARTIFACT | "The remainder of the Address, and its incidental bearings." (L985) has its body at L987. |
| C-3 | ARTIFACT | There is no heading "The Claus & Nagy Assessment."; the Assessment at L1517 has a two-paragraph body (L1519, L1521). |
| C-4 | ARTIFACT | "The structure of the argument." (L843) has its body at L845–853. |
| C-5 | ARTIFACT | The Wickramasinghe 2010 Assessment (L2020) is complete (body at L2022). |
| C-6 | ARTIFACT | The NWA 6445 entry is complete (L2235–2239). |
| C-7 | CLOSED | `### Northwest Africa 6445.` exists (L2235). |
| C-8 | **OPEN (real)** | There is **no** "reception-history chapter". L1521 defers to it ("a question we defer to the reception-history chapter"); related dangling forward references: L1351 ("should be noted in the reception history"), L1381 ("The publication status of this second memoir should be traced"), L414 ("The Implications part (still in preparation)"). The L1521 question can be answered in place from the literature (see X-1 and §11.7, item 1): the tampered stone is a **Montauban Museum** stone (Anders et al. 1964), whereas Claus and Nagy name the **American Museum of Natural History** and the **U.S. National Museum** as their sources (the passage quoted at L1485). A proponent should say both, and say what is *not* known (whether the American samples descend from Montauban stones). |
| C-9 | OPEN | Confirmed. The sentence "cemented together with every crook and cranny mashed together, perhaps in an initially liquid or semi-liquid state" is in the Knyahinya (L2293), Julesburg (L2299) and Saratov (L2305) entries; "well persevered" occurs three times (L2293, 2305, 2317). Album-link wording varies ("Link to the Flickr Album for the Kainsaz Meteorite Thin Section Images." / "...for the Allende Meteorite." / "Link to Image of Northwest Africa 7302 Thin Section on Flickr." / "...Dar al Gani Meteorite Thin Section Images." for DaG 1040). The Moorabie aside (L2317) is also **ambiguous**: "its chondrules, as are all chondrules, are mistaken for various types of fossils" reads either as the claim that chondrules *are* fossils (Hahn's reading, which the Summary treats as refuted for ordinary chondrites) or as a concession that they are *not* — author to say which. See A-16. |

**Pass 1 items (unchanged):**

- **C-1 — Section 6** ends at `#### Assessment.` with no body. Check §7 opening before inserting anything.
- **C-2 — Section 12** ends mid-heading at "The remainder of the Address…". Confirm it resumes at §13.
- **C-3 — Section 21** ends mid-sentence at `#### The Claus & Nagy Assessment.`
- **C-4 — Thomson 1871 excerpt** cuts off at "The structure of the argument." Confirm continuation.
- **C-5 — Section 27** truncates mid-Assessment of Wickramasinghe et al. 2010; continuation should be in §28.
- **C-6 — Section 30** "The Additional Evidence": the Northwest Africa 6445 entry begins and is truncated; confirm continuation.
- **C-7 — Section 31** opens with NWA 6445 with no heading. Add `### Northwest Africa 6445.` to match the other structure entries.
- **C-8 — Section 22** cross-reference "defer[al] to the reception-history chapter" — confirm the chapter exists and the anchor resolves.
- **C-9 — Structure of §31–32 lists.** Standardise the album-link format ("Meteorite Thin Section Images" vs plain "Meteorite"). Knyahinya and Julesberg entries carry near-duplicate wording: tighten without cutting either meteorite. The Moorabie "chondrules mistaken for fossils" aside reads as advocacy inside a catalogue entry — keep the substance, move it to a note, or keep it and mark it as commentary.

---

## 4. Discrepancies to reconcile or attribute

**Pass 2 disposition (read first).** ✔ = checked against the author's transcription of the primary source (public repo in the `solaranamnesis` account); ○ = not checked in Pass 2 (see §8 for where each source lives).

| ID | Status | Evidence and action |
|---|---|---|
| D-1 | PARTLY | No conflict in the repository text: L364 gives no date for Weinland's prediction ("within ten years ... 'a small universally recognized fauna of the meteorites'"); L445 says "In 1881, Weinland predicted ...". The 1881 date rests on the *Das Ausland* sequence; the issue date of Nr. 16 is ○ (`Das-Ausland/1881/16/1`). A footnote, not a rewrite. |
| D-2 | OPEN (attribute) | Hahn: **560** sections (L771, 1091, 2116) from "19 authenticated falls and one find" (L2122). Weinland's account: "over six hundred" (L1315, within a quotation), "six hundred sections ... eighteen" falls (L1119, 1189, 1327); Weinland's own text ✔ says "These cuts, more than six hundred in number, come from eighteen different meteorite falls, mostly duplicates", so the Weinland side is right as quoted. These are counts of different things (Hahn's prepared sections vs. the duplicates he placed in Weinland's hands). Attribute each count to its source in one sentence; do not average (Pass 1 rule stands). |
| D-3 | OPEN (confirmed) | L1812 (the author's own sentence, not a quotation): "two stones, fallen in different years (1821 and 1864)". Alais fell in **1806**: Berzelius's text ✔ and Flight's catalogue ✔ both carry 1806 and Berzelius's text contains no 1821. Correct L1812 to 1806 once the Nature note (○) is confirmed not to say 1821. |
| D-4 | OPEN | L517 "cold-interrior" → "cold-interior". |
| D-5 | OPEN | L356 "which is why started to focus" → "which is why I started to focus"; L665 "nickele-iron" (the author's own English; Rose's German is *Nickeleisen*) → "nickel-iron". |
| D-6 | OPEN (○) | L1143: _succès de rires unanimes_ ("a success of unanimous laughter"), reported from *L'Illustration*. The French source is ○; leave a note rather than a silent fix. |
| D-7 | PARTLY ✔ | Gümbel's Fe 12.32 % and FeO 25.18 % are present in the 1875 transcription (`12,32`, `25,18`) ✔. The "Smith's 27.41 %" figure **does not occur** in the transcription of Smith's *Researches on the Solid Carbon Compounds* ✔, so it must come from a different Smith analysis cited by Gümbel (○ which). Attribute, do not reconcile. |
| D-8 | PARTLY ✔ | Mohr's numerals 1.149, 0.285, 3.521→3.381, 3.589→3.412 and 3.275 are all present in the transcription (German decimal commas) ✔; (5.3 + 1.25)/2 = 3.275 ✔ (L939). **"Toluca" does not occur** in the transcription, although Pass 1 lists it first among the 13 irons (check the spelling or the list); "Pultusk" and "Stannern" occur. |
| D-9 | OPEN | Located: L939 (Mohr Assessment, third registration): "Widmanstätten patterns cannot be artificially reproduced _even today_ ..." It is the author's aside, **not** inside a quotation, and it contradicts the sentence before it ("several of Mohr's premises have not survived"). Not load-bearing; it also hands a critic a reason to doubt the book's mineralogical footing. Cut it, or reword as a dated, attributed remark (author decision). |
| D-10 | PARTLY ✔ | "Roscoe" and the numeral 125 occur in Smith's transcription ✔; the "parts" sentence was not read (○). Footnote that the three numbers are ratios, as Pass 1 says; do not rewrite the quotation. |
| D-11 | OPEN | L1505 mixes "1,650", "1,700" and "1680": make the last "1,680". The counts themselves are ○ (*Nature* 192, 594–596 not accessible). |
| D-12 | CLOSED | L1878 already reads "Deflandre, 1942". (○ whether 1942 is the right year for the species authority.) |
| D-13 | OPEN | L1986: `"survived after dessication for 150 years"` is **inside a quotation**: add `[sic]` and a footnote giving "desiccation"; do not alter the words. |
| D-14 | CLOSED ✔ | Thomson 1871 reads "probable in the highest degree"; the manuscript uses exactly that at L851, 859 and 1009. No "probability" variant exists. |
| D-15 | CLOSED ✔ | A. Thomson's Plymouth address names "Mr. W. N. Hartley in 1872, Messrs. Pode and Ray Lankester in 1873, Dr. Burdon Sanderson ..."; the manuscript's "Hartley (1872)" (L977) is correct. |
| D-16 | ○ | Mohr "Item 6" numbering: not checked. |
| D-17 | ○ | Zöllner "unscientific" (L1011; Thomson at L857, 859): order of the exchange not checked. |
| D-18 | CLOSED | "The Iowa lecture of 1875 treated above" (L1049, 1069; also L919) points to the Gümbel 1875 entry (L895–922), which precedes the 1878 entry, so "above" is right in the final order. |
| D-19 | DONE | The Timofejev entry names the *P. crassum* paradox (L1731; Assessment L1748, "Second, the _P. crassum_ paradox"). Protect it. |
| D-20 | DONE | Mighei provenance and the **74-year** custody gap are stated (L1714, 1748, 1750); the 5 g fragment and the 7,948 kg total at L1714; Van Landingham's chain through "the principal claimant, Dr. Claus" at L1778. Remaining: one *uniform* custody paragraph (R-4). |
| D-21 | OPEN | L2036 "**Able controls were run**" → "**Controls were run**:" (neutral; the clause that follows names the controls). |
| D-22 | **CORRECTED** | Not "different aliquots". The Nature note, quoted at L1776, says "Approximately 670 mg of the Alais meteorite, 470 mg of the Orgueil meteorite"; L1848 correctly reconciles 300 + 373 = 673 mg with "approximately 670 mg". **L1778 ("The Alais sample (470 mg of the stone Berzelius himself analyzed in 1834)") is a slip: Alais is ~670 mg, Orgueil ~470 mg.** Bruderheim 675 mg and Orgueil 469 mg stand (L1848). |
| D-23 *(new)* | OPEN | L1321: "polyp calices of 0.04 mm diameter are unknown in terrestrial corals (0.5 mm being the minimum), an admission of **a tenfold size discrepancy**". Weinland's text ✔ says only that such cups "are not yet known (although there are those with 0.5 mm diameters)", so "being the minimum" is the book's gloss; and 0.5 / 0.04 = 12.5, so "tenfold" is a rounding. Write "more than tenfold" (or "twelvefold") and drop "the minimum" unless a source says it. The admission itself is a hedge worth keeping. |

**Pass 1 items (unchanged):**

- **D-1 — Weinland dates.** §2 has "1880… within ten years" and "In 1881, Weinland predicted". Reconcile against the sources: Weinland's *Die Meteoriten und ihre Organismen* is Hahn 1880; Weinland's prediction is attested in the 1880/81 material and the "not ten years" prophecy recurs at §16–17. Fix to one dating with a footnote.
- **D-2 — Sections counted.** §15 gives Hahn "560" sections; elsewhere "600 sections". Reconcile to Hahn 1880 (560) and mark the ~600 figure as Weinland's count if that is the source. Do not average them.
- **D-3 — Alais fall date.** §25 gives 1821/1864 in one place and "1806 and 1864" in the §25–26 memoir passage; Alais fell in **1806** elsewhere in the document and in Flight's catalogue. Standardise to 1806 and check the source of the "1821" figure before deleting it.
- **D-4 — `cold-interrior proof`** (§3) → "cold-interior proof".
- **D-5 — "which is why started to focus"** (§1) → "which is why I started to focus". **"nickele-iron"** → "nickel-iron".
- **D-6 — "succès de rires unanimes"** — verify against the French source; likely "succès de rire unanime". Leave a note rather than a silent fix.
- **D-7 — Gümbel iron discrepancy.** Fe 12.32 %, FeO 25.18 % vs Smith's 27.41 %. Attribute the discrepancy (which source gives which), do not reconcile.
- **D-8 — Mohr 1875.** Parnallee 1.149 … Stannern 0.285; Agen 3.521→3.381; Salès 3.589→3.412; 13 irons "Toluca…Pultusk = 13" (correct as stated); Mars/Jupiter 5.3/1.25 → 3.275. Check arithmetic in the printed text and footnote the ratios.
- **D-9 — Mohr rebuttal insert in §12** ("even today") reads as an authored aside embedded in quoted material. Recast as an aside outside the quotation or footnote it. Do not alter the quotation itself.
- **D-10 — Roscoe's "sulfur 125, carbon 54, hydrogen 10 parts"** is very likely a ratio, not mass percentages. Flag with a footnote; do not rewrite the quotation.
- **D-11 — Claus & Nagy 1961 counts.** Orgueil A 1,650 elements / 35 contaminants; B 1,700 / 41; Ivuna 1680 / 38. Check decimal and thousands separators for consistency and confirm the figures against *Nature* 192, 594–596.
- **D-12 — `Deflande 1942`** (§26) → **Deflandre**; verify against the 1942 paper.
- **D-13 — "Dessication"** (§27, Hoover et al. 1986, "150 yr") → **sic**; add `[sic]` and a footnote giving the likely "desiccation".
- **D-14 — "probability in the highest degree" vs "probable in the highest degree"** (Thomson). Verify against the 1871 address before choosing.
- **D-15 — "Hartley (1872)"** — name possibly F. H. Bradley / Burdon Sanderson. Verify; do not guess.
- **D-16 — "Item 6"** quote vs Mohr's original enumeration. Check numbering against the original.
- **D-17 — Zöllner "unscientific"** attribution ordering. Confirm who said it and in what order in the exchange.
- **D-18 — "the Iowa lecture of 1875"** cross-reference. Verify the link.
- **D-19 — Timofejev *Protoleiosphaeridium* / *P. crassum* paradox.** The Eocambrian–Lower Cambrian range is the strongest counter-case against the Mighei identification. It is flagged in the source notes; **state it prominently in the text**, do not soft-pedal. This is a proponent credibility issue: the book is stronger if it names the objection first.
- **D-20 — Timofejev provenance.** Mighei 18 June 1889, Kherson / Pervomaisk / Odessa; 7,948 kg fall; 5 g fragment; a **74-year custody gap**. This must appear prominently in that entry, with the parallel to Weinland's chain and the Budapest (Palik) material received by post from Claus & Nagy. Same rule for van Landingham's Alais sample (Berzelius 1834 chain via Dr. Claus). Uniform wording across §25 and the memoir section.
- **D-21 — "Able controls were run"** (§30) → likely "Adjective controls" / "formal controls". Verify; suggest a neutral wording such as "Formal controls were run."
- **D-22 — Van Landingham sample masses.** Alais 300 mg HF + 373 mg HCl = 673 mg; Bruderheim 675 mg; Orgueil 469 mg; Alais elsewhere 470 mg and 470 mg / 5 slides. Check these totals and note the differing Alais masses as different aliquots rather than an error.

---

## 5. Typographical corrections (apply, then spot-check)

**Pass 2 table (use this one).** Every string below was searched for in the manuscript and exists verbatim; lines are for commit `8096d25`. Three Pass 1 rows were wrong or inexact and are corrected or withdrawn here.

| Line | As written (verbatim) | Correct to | Note |
|---|---|---|---|
| L356 | which is why started to focus | which is why I started to focus | |
| L517 | cold-interrior proof | cold-interior proof | |
| L665 | nickele-iron | nickel-iron | the author's English, not a quotation |
| L2074 | renew's Hahn's claim | renews Hahn's claim | |
| L2221 | with an occasionaly inclusion being reddish brown | with an occasional inclusion being reddish brown | Pass 1 mis-quoted the string |
| L2221 | Lost of inclusions | Lots of inclusions | |
| L2173 | despite their being, in the interior one or more circular rings | despite there being, in the interior, one or more circular rings | |
| L2173 | …growth increments in terrestrial organisms *(end of the entry)* | add the final period | |
| L2227 | the dark brownish-black matrix are larger percentage of the total coloration | the dark brownish-black matrix a larger percentage of the total coloration | |
| L2090 | embedded in the meteorite rock matrix | **do not change** | verbatim Hoover (2020) quotation; the Pass 1 row is **withdrawn** |
| L294, 2295, 2299 | Julesberg | Julesburg | TOC text and anchor (`#julesberg`) at L294, heading L2295, text L2299; the Meteoritical Bulletin name is **Julesburg** ✔; L2297 and L2311 already use it |
| L2293, 2305, 2317 | well persevered | well preserved | three occurrences |
| L2299 | perhaps though weathering | perhaps through weathering | |
| L2317 | according the other theories | according to the other theories | |
| L2335 | commmon stain | common stain | |
| L2335 | stunning patters | stunning patterns | |
| L2353 | scattered throughout the matix | scattered throughout the matrix | |
| L2371 | resembling psuedomorphs | probably **pseudopodia** (cf. Structure G, L2197, "pseudopods"), **not** "pseudomorphs" | Pass 1's fix would create a different error; author decision |
| L2371 | one of most revealing finds | one of the most revealing finds | |
| L2377 | Northwest Africa 4723, is similar | Northwest Africa 4723 is similar | remove the comma |
| L2167, 2203, 2263, 2283 | polycistines / Polycistina | polycystines / Polycystina | G-8 |
| L2245 | which are frequently see in these hexagonal crystals that are connected by some kind of tissue | which are frequently seen in these hexagonal crystals ... | rewrite the broken clause |
| L2317 | (exactly my point!) | soften for formal prose, e.g. "(which is the point at issue)" | |
| L2064 | The verdict history will record, and ours concurs provisionally. | tighten, but keep "provisionally" | |
| L2317 | _perfect model forms_ | keep | italics are the author's emphasis |
| L127 / L1083 | TOC entry for Hahn 1880 | see X-2 | broken anchor |
| L1087 | Die Meteorit (Chondrit) und ihre Organismen | **keep** | the Pass 1 row "Der Meteorit (Chondrit)" is **withdrawn**: Hahn's title page reads "Die Meteorit (Chondrit) und ihre Organismen" ✔ (author's transcription) and his headings use "die Meteorit" as a collective feminine singular throughout |
| L1778 | The Alais sample (470 mg of the stone ...) | 670 mg | D-22 |
| L1812 | (1821 and 1864) | (1806 and 1864) | D-3 |
| L1505 | Ivuna with 1680 and 38 | Ivuna with 1,680 and 38 | D-11 |
| L2036 | **Able controls were run** | **Controls were run** | D-21 |

**Pass 1 table (retained for traceability; where the two tables differ, use the Pass 2 table above):**

| Where | As written | Correct to |
|---|---|---|
| §1 | "which is why started to focus" | "which is why I started to focus" |
| §3 | "cold-interrior proof" | "cold-interior proof" |
| §3 | "nickele-iron" | "nickel-iron" |
| §30 | "renew's Hahn's claim" | "renews Hahn's claim" |
| §30 | "occasionally inclusion" | "occasional inclusion" |
| §30 | "Lost of inclusions" | "Lots of inclusions" |
| §30 | "their being, in the interior" | "there being, in the interior" |
| §30 | "the meteorite rock matrix" | "the meteorite matrix" (article redundancy) |
| §30 | "matrix are larger percentage" | "matrix is a larger percentage" |
| §31 | "Julesberg" | "Julesburg" (global) |
| §31 | "well persevered" | "well preserved" |
| §31 | "perhaps though weathering" | "perhaps through weathering" |
| §31 | "according the other theories" | "according to the other theories" |
| §31 | "commmon" | "common" |
| §31 | "stunning patters" | "stunning patterns" |
| §31 | "matix" | "matrix" |
| §31 | "psuedomorphs" | "pseudomorphs" |
| §31 | "one of most" | "one of the most" |
| §31 | "Northwest Africa 4723, is similar" | remove comma splice |
| §§31–32 | "polycistines" | "polycystines" |
| §31 | "frequently see[d] in these hexagonal crystals" | rewrite the broken sentence |
| §31 | "(exactly my point!)" | soften to a note in formal prose |
| §30 | "the verdict history will record, and ours concurs provisionally" | tighten, but keep **"provisionally"** |
| §30 | "_perfect model forms_" | confirm italics are intentional; keep if quoted |
| §32 | "The Meteorite (Chondrite)" (§2 title) | "Der Meteorit (Chondrit)" (correct German title form) |

**Protect verbatim:** quoted primary-source phrases such as "The sun and the collodion together do not deceive," and the English translations of German passages. Typos inside quotations are corrected only with `[sic]` or a footnote.

---

## 6. Load-bearing content — do not trim

These passages carry the book. Edit for mechanics, never for length.

### 6.1 Method (Section 1)
136 thin sections; source — Encyclopedia of Meteorites Collections and IMCA dealers; OMAX 4x/0.25 and 10x/0.25 objectives; LMScope adapter; Nikon Z6 / D810; Zerene Stacker, GIMP, Picture Window Pro, ImageMagick, digiCamControl; ~4 weeks per gigapixel mosaic; paired plane-/cross-polarised light; four tests; fusion crust 1–3 mm. **No viable-organism claims — strictly fossil; keep the disclaimer prominent.**

### 6.2 Historical spine
Berzelius 1834 (Alais); Hahn 1880; Weinland 1880/81; Karsten; Vogt 1882; ALH84001 1996; Nagy; Claus; Pflug; Hoyle; Wickramasinghe; Wainwright; Hoover (Orgueil low/no nitrogen).

### 6.3 Key dossiers (keep numbers and attributions exactly)
- **Biot 1803** (L'Aigle, 6 floréal an 11): ellipse ~2.5 × 1 leagues, SE–NW, declination ~22°; masses to 8.5 kg; Thénard: silica 46, oxidised iron 45, magnesia 10, nickel 2, sulfur ~5.
- **Chladni 1819:** fireball and dust/soft-fall registers; soap-bubble doctrine; Barbotan 1790; Siena 1794 de' Vegni quotation. 8 March 1796 fall (Storche, Krostwitz, Lausske) with **German quotations and translations — both languages**.
- **Wöhler (Kaba 1857 fall):** C 0.58 %, Fe 2.88 %, Ni 1.37 %, silica 34.24 %, 0.036 g CO₂ from 1.680 g stone.
- **Cloëz (Orgueil, 14 May 1864):** C 63.45 / H 5.98 / O 30.57; 5.92 % total carbon; 9.06 % water; 5.30 % soluble salts; breunnerite ~0.5 % CO₂, rhombohedron 105–107°. *Comptes rendus* sessions 16/23/30 May, 13/20/27 June, 11 July, 14 Nov 1864; Rose read Aug 1862 / June 1863, printed to 4 July 1864.
- **Acoustic evidence:** sound-speed delays (333 m/s; 4 min at Astaffort); Laussedat 15–20 km vs Lespiault ≥30 km — **retain the attribution**, and §7's "a little less than 40 km" as a footnote; do not harmonise. Note audible sound to 280 km and limits 430/520 km.
- **Orgueil dossier (§7):** hot stones, scorched turf, 14 May 1864; deliquescence, quartz-sand adhesion, pyrite → sulfates/hyposulfites, 7 % water re-adsorbed after 110° drying; Daubrée *Complément* (stones cold, double crust *fritte* + *bourrelet*, bell-jar conservation protocol). Ricochet: ellipse 20 km × 4 km, Tarn–Garonne; 15 kg recovered; Beaudanger 2 kg; Payen's Santander azimuth through Nérac, 7 h 58 m.
- **Hedges to keep unaltered:** Chladni's *Uredo nivalis* refutation; Rose's "no biological claim"; Berzelius/Wöhler withholding inference; Flammarion-alone escalation to Berthelot caution; Vogt's reciprocal omission (carbonaceous stones untouched); Palik "Part of the filaments… may possibly be indigenous."
- **Richter 1865** (*Zur Darwin'schen Lehre*): "Omne vivum ab aeternitate e cellula"; frame Richter as inference-maker, not analyst.
- **Haidinger 1866, Knyahinya:** ~1000 stones, 400–500 kg (8–10 Zentner), ellipse 8000 × 3000 klafter, giant ≈300 kg; Hahn cut 360 of 560 sections; discordant thermal testimony — **register it, do not resolve it**.
- **§9:** carbonaceous chemistry (Alais, Cold Bokkeveld, Kaba, Orgueil) and the fossils claimed in ordinary chondrites are **disjoint dockets — keep them separate.**
- **Helmholtz 1871 lecture and the Dec 1873 Thomson–Tait translator's preface:** priority over Thomson's Edinburgh address; Zöllner's reply; preface as the citation of record.
- **Thomson 1871:** verify the Vesuvius/colonial analogy and the "countless seed-bearing meteoric stones" block quote. **Cohn:** bacterium 0.0000000015 mg, 60 °C limit, −18° freezing, Prometheus simile; keep *auf organische Bildung hindeutet*.
- **Gümbel 1875:** Iowa fall 12 Feb 1875 (~150 kg; 1,500 g via Prof. Hinrichs; assistant "Ad. Schwager"; Fe 12.32 %, troilite 5.25, soluble 48.11, insoluble 34.32). **Mohr 1875** figures as in D-8.
- **Smith 1876:** Alais/Cold Bokkeveld/Kaba/Orgueil ~3, 2, 0.6, 6 % C; celestialite m.p. ~120 °C; Roscoe sulfur/carbon/hydrogen "parts" (D-10); **the contamination / chain-of-custody passage — preserve verbatim.** A. Thomson, Plymouth 15 Aug 1877; transport-discounting block quote intact.
- **Flight 1877 catalogue:** Alais 1806, Cold Bokkeveld 1838, Sevier 1840, Kaba 1857, Cranbourne 1861, Orgueil 1864, Goalpara c.1867, Ornans 1868, Hessle 1869, Ovifak 1870. Check chemistry: Alais C 2.5 % (Thénard), 3.05 % (Berzelius), 3.36 % (Roscoe); Goalpara 0.85 %; Ovifak 3.67 %; Sevier 15 mg/2 g, m.p. 114–120 °C. Thomson died 28 Nov 1876; Kelvin "moss-grown fragments…", "twenty or thirty seconds".
- **Gümbel 1878:** lecture 9 Feb 1878, Munich *Sitzungsberichte* Band VIII; falls Mauerkirchen 1768, Eichstädt 1785, Massing 1803, Schönenberg 1846, Krähenberg 1869, Würzburg 1103/04 (possibly iron).
- **Hahn:** *Die Urzelle* 1879; 1880 (*Die Meteorite und ihre Organismen*, Laupp, 32 plates, 142 figures; ratios "3/20"/"16/20"; 0.2–3 mm organisms; Tübingen/Reichenbach collection; *Urania*, *Hahnia meteoritica*). Verdict formula: **"facts right, reading wrong; arguable, never demonstrated."**
- **Weinland:** Favositinae criteria, mural pores 200–480×; calice 0.05 mm, stock 0.90 mm.
- **Rzehak:** Tieschitz 15 July 1878; Dumas lecture 3 Jan 1881; "Une erreur de savant allemand," *L'Illustration*.
- **1881 refutations and rejoinder** (*Das Ausland* Nr. 16 → 20 → 26 → 37): Hahn's five criteria; genera *Urania*, *Hania*, *Pectiscus*; *Favosites polymorphus*; *Eozoon canadense*; Brünn March report, article 25 Apr, rejoinder Nr. 26 (June), reply July; Karsten *Die Natur* Nos. 14–16. Weinland ~600 sections, ~a dozen "Prachtexemplare"; crinoids → foraminifera/radiolaria; prophecy "not ten years".
- **Foreground the rejoinder's strengths:** walls vs fractures; curves vs angles; the petrefaction principle; Daubrée's unfulfilled specimen request — **flag unresolved** (Hahn unpublished vs Rzehak published; verify against *Comptes rendus* and *Leopoldina*). Retain the *tu quoque* on terrestrial olivine/enstatite and *Eozoon* "twice posed, never answered."
- **Karsten 1881:** Hysterophyme doctrine; 150 °C life, −100 °C bacteria; Knyahinya saprophytic algae. **Amplify Karsten as ally:** Knyahinya spherule, Prof. Metzger's drawing; "organised structure" re-determined as a colourless filamentous alga (*Leptomitus*/*Leptothrix*); Reinsch's Saxon coal parallel; Widmanstätten-as-plant-cells — **flag as speculative**.
- **Weinland 1882 (Esslingen):** *Über die in Meteoriten entdeckten Tierreste*; 600+ slides, 18 falls, ~50 species; *Urania salve*, *Hahnia*, *Calamiscus gümbelii*, *Eulophiscus quenstedtii*; preparator Pauline Schloz; calices 0.04 mm vs 0.5 mm terrestrial ("tenfold size discrepancy").
- **Vogt 1882:** *Les Prétendus Organismes des Météorites*; five criteria; Knyahinya "rien que des cristaux"; Daubrée/Meunier artificial enstatites; the Gümbel quotation-mutilation (omitted "on other carbonaceous meteorites"); nine propositions; second memoir with Monnier, 13 Dec 1881.
- **Arrhenius 1906:** *Världarnas Utveckling*, 4th ed.; Schwarzschild 0.00016 mm; −220 °C; 3.5 × 10⁻¹⁰ esu; Alpha Centauri 9,000 yr.
- **Kirkpatrick 1916:** *Nummulites*; 1700/1600 °C experiments; Melbourne (Cranbourne) rust.
- **Claus & Nagy 1961** (*Nature* 192, 594–596): Orgueil A/B, Ivuna, Murray, Mighei; five "organised element" types; falls Ivuna 16 Dec 1938, Murray 20 Sep 1950, Mighei 18 Jun 1889. **FSA 1962:** heavy fraction ρ > 2.31; repetition <5 %, density "greater than 3.33"; Nagy rebuttal ρ < 1.5; keep the quotable concession "There is no doubt that the organized elements are extra-terrestrial…".
- **Staplin:** AMNH + U.S. National Museum ~2 g; Imperial Oil via Nagy/Meinschein; contaminants (bacteria, fungal spores, gymnospermous bits, two polyporate pollen grains; one *Cicatricosisporites* + ~six subreticulate grains); *Caelestites sexangulatus*, *Clausisphaera fissa* (~23 μm); *Protoleiosphaeridium* Timofeev 1959.
- **Palik:** Budapest, Eötvös Loránd; material by post from Claus & Nagy — flag inherited-custody weakness (Weinland parallel); six filaments 3–23 μm wide, 40–170 μm long.
- **Timofejev:** Mighei; HF → HNO₃ → KMnO₄ → heavy-liquid ρ 2.2, 3000 rpm, 10 min; six taxa incl. *P. crassum* (D-19); Vernadsky quotation 27 Feb 1938; Bryusov verse; Russian→German→English double-translation caveat belongs in an editorial header.
- **Balance rule:** keep every assessment's counter-case ((a)(b)(c) Staplin; the four-point ledger for Palik) — do not trim caveats. Note where quotations in FSA/Staplin are unflagged for translation.

---

### 6.4 Sections 25–32 (load-bearing, alongside §6.3)
- **§25 — Van Landingham 1965 *Nature* note:** Alais 470 mg; Berzelius 1834 chain via Dr. Claus (custody caution); 15 slides, 5 with possible recent organisms; Figs. 1–4, 30 indigenous forms; Fig. 3 body 28–31 μm; convergence argument (Biot standard).
- **§25–26 — Van Landingham 1965 *Nova Hedwigia* 10(1–2), 161–176 + Plates 144–149:** abstract, 26 microfossils; new genera *Staplinites*, *Clausites*; species *S. tetragonalis*, *C. claviformis*, *Ellipsoidella palikiana*; Bruderheim control 675 mg (D-22); Orgueil 469 mg; replicative taxa (*Chlorococcites minima*, *Apophoreta aethrodescensa* 27 μm, *Caelestites sexangulatus* abundant); Staplin Types A, D–F, H–P; comparisons to *Deunffia furcata* Downie 1960, *Baltisphaeridium ramusculosum* Deflandre 1942, *Hymenamphiastra cyanocrysta* Laubenfels 1932; 52 figures, 6 plates.
- **§26 — Nagy 1975** *Carbonaceous Meteorites* (Elsevier; 747 pp, 110 figs, Urey preface); chapter guide; three closing quotations ("non-biological, particulate organic matter"; "cannot exclude *per se*"; "resist speculating"); HathiTrust link.
- **§26–27 — Pflug 1984** (Wickramasinghe ed., pp. 24–37, ISBN 090644957X / 9780906449578); in-situ demineralisation on membrane filters; Murchison A–F, Orgueil D-type; 10–500 nm particles; Raman 1610/1430 cm⁻¹; UV 225 nm.
- **§27 — Hoover, Hoyle, Wickramasinghe et al. 1986:** 2200 Å feature; 60/40 diatom–carbon mix; 8.7/12.7 μm peaks; silicalemma; "dessication" 150 yr (D-13). **Wickramasinghe et al. 2010:** arXiv:1008.3860; 41 km ISRO balloons Jan 2001; acritarch-like spheres ~10 μm; viability claim.
- **§28 — verdict formula:** morphology remains, after 128 years, the entire substance of the fossil claim; the chemical case for extraterrestrial organics is "abundant and secure." **Hoover 2011** (CI1 cyanobacteria; Orgueil, Alais, Ivuna; FE-SEM/EDS; nitrogen-below-detection indigenousness; δ¹³C ≈ +60 ‰ in Ivuna/Orgueil carbonates) — verdict: repeats Hahn's weakness, because a genuinely ancient terrestrial contaminant would also be nitrogen-poor. **Wickramasinghe et al. 2013** (Polonnaruwa, 29 Dec 2012; diatom frustules; red rain; "unimpeachable" — Weinland's gesture, not Hahn's).
- **§29 — Hoover 2020 Orgueil atlas:** forty plates, sixteen years' work; absence-based contamination arguments (missing protein amino acids, missing cytosine/thymine) praised as "the most original contributions… since Pflug's candour"; plates 30–31: pennate diatom frustules, magnetosome chains, Tan & Van Landingham 1967 disputed images; verdict: **"better photographed and no better certified."** Summary table of 44 entries, 1803–2020, restates the chronology.
- **§30 — six cumulative conclusions:** organic chemistry secure; the heat objection answered (~200 °C); structures real; controls stricter; no null hypothesis exhausted; the remaining question is interpretation and custody, not method. **"The Additional Evidence"** (author: Solar Anamnesis; focus-stacked photomicrographs): Structures A–H with meteorite lists (Allende, NWA 5930/2224/2892/11344/8773, Saratov, Knyahinya, Borkut, Dar al Gani 1040, Selma, etc.); analogies to sponges, foraminifera, radiolarians, corals (Structure E matches Vogt's Fig. 1, smalt blue, Knyahinya Table 1 Fig. 4); carbonaceous sections (Kainsaz, Moss, Murchison, Allende CAIs).

### 6.5 Additions found in Pass 2 (protect these too)

- **The manuscript's own self-limiting sentences:** "Note: this test cannot by itself distinguish a fossil from a crystal; it establishes where a form belongs and what its optical structure is." (L390); "Optical continuity _alone_ does not distinguish these from an abiotic single crystal with skeletal or radial growth." (L2161); "Departures from circular geometry suggest either: _(a)_ a different biological category, or _(b)_ oblique sectioning of three-dimensional forms." (L2173); "It does not claim that any single photograph proves a fossil" and "strictly _fossil_" (L443). They are the reason a hostile reader cannot call the book naive; edit around them, never through them.
- **In-specimen replication:** for NWA 2224 a reflected-light gigapixel image was made on the fragment *before* it was sectioned, and all gigapixel images of that specimen come from the same fragment at different layers (L2263). Protect and elevate (E-10).
- **Continuity with the 19th-century figures:** Structure E ↔ Hahn's Table 1, Fig. 4 (Knyahinya) ↔ Vogt's Fig. 1, section *c* ↔ "smalt blue" in Hahn and Weinland (L2185). It is the best-documented correspondence in the Additional Evidence.
- **The invitation and the standard:** "I invite the reader to lay them beside mine" (L386) and "Not with _words_, but with _photographs_: that is the standard this book holds itself to." (L392). (The universals around them are A-3; the invitation stays.)
- **Counter-case ledgers:** the (a)(b)(c) counter-case in the Staplin Assessment, the four-point ledger in the Palik Assessment, the *P. crassum* paradox (L1748), the custody caution at L1778, and Kirkpatrick as "the cautionary case" (L2145).
- **Summary quotations** must keep matching the entries (45 of the 48 quoted strings in the Summary match entry text verbatim after stripping emphasis markers; the other 3 match the Introduction, L443). Check the Summary before rewording any quoted sentence.

---

## 7. Rhetorical recommendations (proponent self-discipline)

**Pass 2 disposition (read first).**

| ID | Status | Evidence and action |
|---|---|---|
| R-1 | OPEN (core) | See Q-1 and the table in §11.5: the manuscript already says which behaviour is seen for Structures A, B/D/E (via NWA 2892) and F, and is silent for the rest. Collect those statements at Test three (L390) and add the rotation test (E-2). |
| R-2 | OPEN | The period rhetoric is still unframed: "Parvenu" L1151, 1167, 1249; "enraged" L1151; "study a little chemistry" L1241, 1249, 1261; "unehrlich" L1179. Keep, attribute, and mark as period rhetoric. |
| R-3 | OPEN | Draft the proponent counters (unfigured specimens; the *some* → *all* gap; the Daubrée specimen request). |
| R-4 | OPEN (partly done) | D-19 and D-20 are satisfied inside the entries; the **single custody paragraph** is still missing, and it should now include the Montauban stone (§11.7, item 1). |
| R-5 | OPEN | The Hoover 2011 Assessment states the nitrogen counter (L2040). The sentence "the same standard applies to the Orgueil atlas" is not yet said (L2102 argues a different, absence-based case). See A-1 and A-13. |
| R-6 | PARTLY DONE | "arguable, never demonstrated" is used at L1103 (Hahn), 1433, 1750, 1924, 2044 and 2145; "arguable and newly defensible" at L1521. Not yet applied to the Weinland (L1121–1127, 1325–1329) and Van Landingham (L1818–1822, 1882–1890) Assessments, as Pass 1 asked. |
| R-7 | OPEN | See E-3 and the specimen table (§11.6). |

*New (Pass 2):*

- **R-8 — Adopt the opposition's own yardsticks.** Brasier et al. (*Nature* 416, 76–81, 2002) wrote that "Ancient filamentous structures should not be accepted as being of biological origin until all possibilities of their non-biological origin have been exhausted." ✔ That is the standard the book's own sixth conclusion already invokes (L2141: "unexhausted by every null hypothesis"). Quote it, then show the ledger (§11.4). Likewise place each Structure on the "ladder of life detection" (Neveu et al. 2018, *Astrobiology*) ✔, which also gives the ALH84001 aside (L366) a job beyond rhetoric.
- **R-9 — Name the contamination affair first, with its facts.** The Orgueil tampering is the best-known objection to Orgueil-based claims; the book mentions it only as "certain museum specimens of Orgueil had been **deliberately tampered with**" (L1521; again at L2145). State the facts (stone, museum, contents, date, authors), then the book's custody standard (§11.7, item 1).
- **R-10 — Keep the register of the Assessments.** The Assessments are sober ("We render the verdict ..."). L2104 (Hoover 2020) is the outlier: a sentence fragment ("However, as this is a criticism laid at ..."), an exclamation ("and proves it to be otherwise!") and a loaded phrase ("has of course encountered only antipathy"). A proponent's authority rests on the register. See A-13.
- **R-11 — Give the best abiotic witness a voice.** The chondrule reading of the "organisms" is the book's main opponent after Vogt, and its primary texts (Sorby, Tschermak, Maskelyne, Rammelsberg, vom Rath, Websky) are already transcribed in the author's account (§8, last paragraph), yet Sorby appears only in passing (L1057, L1327). One short entry in the same format (testimony, then Assessment in the book's own voice) would complete the dialectic the Literature section is built on ("name the objection first") at the cost of a few pages. Author decision; do not add an entry without the author's reading of the source.

**Pass 1 items (unchanged):**

- **R-1 — Resolve the optical-agreement tension prematurely and the book loses credibility.** Q-1 is the single most important fix. The manuscript's strongest move is that it states its tests before the evidence. Keep the test, state honestly which structures pass which way, and note where the test is ambiguous. Do not let the contamination paragraph and the fossil conclusion speak past each other.
- **R-2 — Soften, annotate, keep the substance of the 1881 polemic.** "Parvenu," "enraged Darwinian," "study a little chemistry," "unehrliche" — keep the historical quotation (with attribution) but frame it as period rhetoric, not as the book's own voice.
- **R-3 — Draft proponent counters to Rzehak's criticisms** in the margin: unfigured specimens; the *some* → *all* gap; the Daubrée specimen request. This is the rejoinder's strongest ground.
- **R-4 — The custody problem is the book's Achilles heel; confront it.** Weinland's material, the Budapest filaments by post, the Mighei 5 g fragment after 74 years, the Alais chain via Claus. Treat these as a *pattern* the book names itself, with one consistent paragraph of custody standards. If the book names it first, the objection loses its force.
- **R-5 — Hoover 2011 is the book's own test case that fails.** Do not hide it. The nitrogen-poor-contaminant counter is sound and the book already states it; keep it and add that the same standard applies to the Orgueil atlas.
- **R-6 — "Facts right, reading wrong; arguable, never demonstrated."** Use this formula consistently for Hahn, Weinland, and van Landingham — it is the fairest thing the manuscript says about its predecessors, and it contrasts with the modern failure modes (nitrogen, custody) the book must convict itself on.
- **R-7 — Do not let the "additional evidence" section drift into advocacy.** The structure plates must carry method, scale, control, and provenance for each specimen, as §1 promised. Add the missing provenance lines where absent rather than trimming the list.

---

## 8. Verification checklist (external sources — must be checked before build)

**Pass 2 status (read first).** ✔ = verified in Pass 2 · ○ = not verified. "Numerals present" means the figure occurs in the author's own transcription of the source (public repo, `solaranamnesis` account), which is evidence of a faithful transcription of the number, not of the surrounding sentence. The Literature entries from Biot to Pflug were **not** read line by line against their sources in Pass 2 (see "Pass 2 at a glance"); the kit at the end of this section makes that a one-sitting job.

| ID | Status | Result / what remains |
|---|---|---|
| V-1 | CLOSED for GitHub | 29 distinct targets resolve. Untested: 128 `flic.kr` links, 10 `doi.org`, 4 arXiv, 4 YouTube, 2 ResearchGate, ADS, HathiTrust, Google Scholar, archive.org, 12 Wikimedia, blog and CDN links. Two DOIs confirmed by the Nature records (10.1038/1931123a0, 10.1038/208947a0). |
| V-2 Biot | PARTLY ✔ | The transcription contains *floréal* (×11), *lieues*, *livres*, Thénard, magnésie, soufre. The specific figures (ellipse, 22°, 8.5 kg, 46/45/10/2/5) ○. The token "nickel" does not occur (check the 19th-century spelling). |
| V-3 Chladni | ○ | `feuermeteor/full-text-german.md` (≈920 KB; grep, do not print). |
| V-4 Wöhler | ✔ numerals | 0,58; 2,88; 1,37; 34,24; 0,036; 1,680 and the fall year 1857 are present. The paper year 1858 is **not** in the transcription; it rests on the earlier continuity pass ○. |
| V-5 Cloëz | ✔ numerals | 63,45; 5,98; 30,57; 5,92; 9,06; 5,30 and the angles 105 and 107 are present in the dossier. *Comptes rendus* session dates ○. |
| V-6 | PARTLY ✔ | 333, *Astaffort* (×8), *Laussedat* (×6), *Lespiault* (×22) present. Attribution of each distance to the right author ○. |
| V-7 | PARTLY ✔ | *Beaudanger*, *Santander* and "7 h" present in the dossier; *bourrelet* (×4), *fritte* (×3), *cloche* (×2) in the *Complément*. Ellipse, 15 kg, "110°/7 %" ○. |
| V-8 Haidinger | PARTLY ✔ | 8000, 3000, *Klafter*, *Zentner*, 1000 present. Giant ≈300 kg; "discordant thermal testimony registered, not resolved" ○. |
| V-9, V-10 | ✔ phrases | "countless seed-bearing meteoric stones" ✔; "probable in the highest degree" ✔ (D-14 closed); *Vesuvius* ✔; the token "colonist" does **not** occur (check how the analogy is worded). Priority, preface and Zöllner items ○. |
| V-11 Cohn | ✔ | 0,0000000015; *Prometheus*; "organische Bildung"; 60°; 18° all present. |
| V-12 | PARTLY ✔ | Mohr numerals ✔ (D-8). Gümbel 1875 numerals present ✔ in `Iowa-Steinmeteoriten/full-text-german.md`: 12,32; 25,18; 5,25; 48,11; 34,32; *Hinrichs*; *Schwager*; 150; 1500; "12. Februar". Sentences ○. |
| V-13 Smith | PARTLY ✔ | *celestialite*, *Roscoe*, 125, 120° present; the carbon percentages ○. |
| V-14 Flight | ✔ | All ten catalogue years (1806, 1838, 1840, 1857, 1861, 1864, 1867, 1868, 1869, 1870), 3.05, 3.36, 0.85, 3.67, "moss-grown" and "twenty or thirty seconds" present. The Summary's "nine falls" (L2118) ○: count the falls in the catalogue. |
| V-15 | ✔ | `Bayern-Steinmeteoriten/full-text-german.md`: "Sitzung vom 9. Februar 1878" ✔; Mauerkirchen, Eichstädt, Massing, Schönenberg, Krähenberg and Würzburg all occur ✔. The closing sentence ("Vielleicht gelingt es dennoch ... die Anwesenheit organischer Wesen auf außerirdischen Himmelskörpern nachzuweisen") is in the 1878 lecture and is **not** in the 1875 lecture ✔, which matches L1049 and L1069. The clause "oder an anderen kohligen Meteoriten" (the words Vogt is said to omit) is in Gümbel's original ✔; Vogt's text itself ○ (V-20). |
| V-16, V-17 Hahn | PARTLY ✔ | Title page: "32 Tafeln mit 142 Abbildungen", Lichtdruck von Martin Rommel, Tübingen 1880, Laupp ✔. Ratios, 560, Reichenbach collection ○. |
| V-18 | ○ | Rzehak and the *Das Ausland* sequence. |
| V-19 Weinland 1882 | PARTLY ✔ | "more than fifty different species" ✔ and "more than six hundred in number, from eighteen different meteorite falls" ✔ (D-2) present; the preparator *Schloz* is named ✔; calice sizes 0.04 and 0.5 mm present (D-23). **16** distinct meteorite genus names occur in the English transcription (Hahnia, Urania, Pectiscus, Phormiscus, Euplocamus, Brochosphaera, Dicheliscus, Calamiscus, Bosea, Thyriscus, Goniobrochus, Callaion, Glossiscus, Carydion, Eulophiscus, Crobyliscus), which supports the Introduction's "sixteen genera" (L364) provided *Euplocamus* and *Bosea* are Weinland's own usages ○. The entry (L1321) gives no count (it says corals are "three genera", crinoids "three doubtful forms"): add one sentence. |
| V-20, V-21 | ○ | Vogt; Arrhenius. |
| V-22 | PARTLY ✔ | DOI 10.1038/192594a0 as in the manuscript; pagination ○. The 1962 *Nature* reply of Nagy, Claus & Hennessy (193, 1129) reports the same organized elements in **Tonk and Alais** as well as Orgueil and Ivuna ✔ (page and text excerpt). |
| V-23 | ✔ citation | Fitch, Schwarcz & Anders, *Nature* 193, 1123–1125 (1962), doi 10.1038/1931123a0 ✔ (Enrico Fermi Institute, Chicago). Numbers ○. |
| V-24 to V-26 | ○ | Staplin, Palik, Timofejev. (The Timofejev provenance statements are in the text: D-19, D-20.) |
| V-27 | ✔ citation, CORRECTED | VANLANDINGHAM, S., *Nature* 208, 947–948 (1965), doi 10.1038/208947a0 ✔ (the Nature record uses this author form). Masses: see D-22. |
| V-28 to V-31 | ○ | Nagy 1975; Pflug 1984; Hoover et al. 1986; Wickramasinghe et al. 2010. |
| V-32 Hoover 2011 | PARTLY ✔ | Reception verified (A-13). Journal volume and pages are still missing from the manuscript ○. |
| V-33, V-34 | ○ | Polonnaruwa 2012–13; Hoover 2020 atlas. |
| V-35 | PARTLY ✔ | See the specimen table, §11.6 (verified rows and the list still to fill). |
| V-36 *(new)* | ○ | "the fusion crust is a clearly distinguishable 1-3 mm. dark black feature" (L392): say on which stones it was measured, and separate crust from heat-affected zone. Genge & Grady, *Meteoritics & Planetary Science* 34, 341–356 (1999) ✔ is the standard survey of fusion crusts; its thickness figures were not checked ○. |
| V-37 *(new)* | ✔ | Hahn's German title is correct as printed (T-table). |
| V-38 *(new)* | PARTLY ✔ | Orgueil contamination facts: §11.7, item 1; the page range of *Science* 146 ○. |
| V-39 *(new)* | ○ | McKay et al. 1996, *Science* 273, 924–930 (cited from memory; the ALH84001 aside at L366 should carry a reference). |

**Verification kit — where each source lives** (all public; fetch with `gh api -H "Accept: application/vnd.github.raw" "repos/solaranamnesis/<repo>/contents/<path>?ref=<ref>"`; files up to 1 MB):

| Entry | Repo / path (ref) |
|---|---|
| Biot 1803 | `jean-baptiste-biot` / `relation-voyage-orne-meteore-aigle/full-text-french.md` (main) |
| Chladni 1819 | `Ernst-Florens-Friedrich-Chladni` / `feuermeteor/full-text-german.md` (main) |
| Berzelius 1834 | `Jacob-Berzelius` / `uber-meteorsteine/full-text-german-gfm.md` (main) |
| Wöhler | `Friedrich-Wohler` / `uber-bestandtheile-meteorsteines-kaba/full-text-german-gfm.md` (main) |
| Flammarion | `camille-flammarion` / `pluralite-des-mondes-habites/full-text-french-1877-gfm.md` (main) |
| Rose | `Gustav-Rose` / `Beschreibung-und-einteilung-der-meteoriten/full-text-german-gfm.md` (**master**) |
| Orgueil dossier | `gabriel-auguste-daubree` / `note-sur-meteorite-orgueil/full-text-french.md` (main) |
| Daubrée *Complément* | `gabriel-auguste-daubree` / `chute-de-meteorites/full-text-french.md` (main) |
| Richter | `hermann-eberhard-friedrich-richter` / `zur-darwinschen-lehre/full-text-german-gfm.md` (main) |
| Haidinger | `karl-von-haidinger` / `meteorsteinfall-1866-knyahinya/full-text-german.md` (main) |
| Helmholtz | `hermann-von-helmholtz` / `uber-die-entstehung-des-planetensystems/full-text-german.md` (main) |
| W. Thomson | `william-thomson` / `address-william-thomson-1871/full-text-english.md` (main) |
| Cohn | `ferdinand-julius-cohn` / `uber-bakterien/full-text-german-gfm.md` (main) |
| Gümbel 1875, 1878 | `Karl-Wilhelm-von-Gumbel` (**master**) / `Iowa-Steinmeteoriten/full-text-german.md` (1875) and `Bayern-Steinmeteoriten/full-text-german.md` (1878); English versions alongside |
| Mohr | `karl-friedrich-mohr` / `uber-die-natur-entstehungsart-meteorite/full-text-german.md` (main) |
| J. L. Smith | `john-lawrence-smith` / `researches-solid-carbon-meteorites/full-text-english.md` (main) |
| A. Thomson | `allen-thomson` / `plymouth-meeting-british-association-sciences/full-text-english.md` (main) |
| Flight | `walter-flight` / `meteorites-and-origin-life/full-text-english.md` (main) |
| Hahn 1879, 1880 | `ottohahn` (**master**) / `Die-Urzelle` and `DIE-METEORITE-(CHONDRITE)-UND-IHRE-ORGANISMEN` (URL-encode the parentheses) |
| *Das Ausland* 1881 | `Das-Ausland` (**master**) / `1881/16/1`, `1881/20/5`, `1881/26/1`, `1881/37/4` |
| Karsten, Vogt | `Hermann-Karsten`, `Karl-Christoph-Vogt` (**master**; list the repos first) |
| Weinland 1882 | `David-Friedrich-Weinland` (**master**) / `Uber-die-in-Meteoriten-entdeckten-Tierreste/full-text-english.md` and `full-text-german.md` |
| Arrhenius, Kirkpatrick | `svante-august-arrhenius`, `randolph-kirkpatrick` (main; list the repos first) |

Other repos in the same account that bear on the argument and are **not yet cited** in the manuscript: `henry-clifton-sorby`, `Gustav-Tschermak`, `nevil-story-maskelyne`, `karl-rammelsberg`, `gerhard-vom-rath`, `Christian-Friedrich-Martin-Websky`, `marcellin-berthelot`, `august-emanuel-von-reuss` (cited only for one Bryozoa plate, L2311), `paul-reinsch`, `Richard-von-Drasche`, and `jahreshefte-des-vereins-fur-vaterlandische-naturkunde-in-wurttemberg` (the venue of Weinland 1882). The first group is the mineralogical school whose chondrule reading is the book's main abiotic opponent (Sorby is named only in passing, L1057 and L1327): see R-11.

**Pass 1 table (unchanged):**

| ID | Item | Where |
|---|---|---|
| V-1 | All GitHub `solaranamnesis` links resolve | G-3 |
| V-2 | Biot 1803 orbit geometry, masses, Thénard analysis | §3 |
| V-3 | Chladni 1819 quotations and the 1796 fall ingress | §3–4 |
| V-4 | Wöhler 1857 Kaba analysis figures | §5 |
| V-5 | Cloëz Orgueil chemistry and the *Comptes rendus* session dates | §6 |
| V-6 | Sound-speed delays: 333 m/s; 4 min Astaffort; Laussedat vs Lespiault distances | §4–7 |
| V-7 | Orgueil fall ellipse 20 × 4 km; 15 kg; Beaudanger 2 kg; Payen's azimuth, 7 h 58 m | §7 |
| V-8 | Haidinger 1866 Knyahinya: 1000 stones, 400–500 kg, 8000 × 3000 klafter, giant ≈300 kg | §8 |
| V-9 | Helmholtz 1871 vs Thomson 1871 priority; Dec 1873 preface; Zöllner reply | §10–11 |
| V-10 | Thomson 1871 "countless seed-bearing meteoric stones" and Vesuvius analogy | §11 |
| V-11 | Cohn's figures: 0.0000000015 mg; 60 °C; −18 °C; Prometheus simile | §11 |
| V-12 | Gümbel 1875 Iowa chemistry; Mohr 1875 ratios and the 13-iron list | §13–14 |
| V-13 | Smith 1876 carbon figures; celestialite m.p.; Roscoe "parts" | §14–15 |
| V-14 | Flight 1877 catalogue entries and chemistry | §15 |
| V-15 | Gümbel 1878 lecture on 9 Feb 1878; Munich *Sitzungsberichte* Band VIII | §16 |
| V-16 | Hahn 1880 details: 32 plates, 142 figures, ratios, Tübingen collection | §15 |
| V-17 | Hahn/Weinland section counts (D-2) | §15–16 |
| V-18 | Rzehak 1881 items and the *Das Ausland* sequence 16→20→26→37 | §16–17 |
| V-19 | Weinland 1882: calice sizes and slide count | §18 |
| V-20 | Vogt 1882 quotation and the omitted phrase | §19 |
| V-21 | Arrhenius 1906 figures; Alpha Centauri transit time | §20 |
| V-22 | Claus & Nagy 1961 counts; *Nature* pagination | §21–22 |
| V-23 | FSA 1962 density and heavy-liquid figures; Nagy's rebuttal | §22 |
| V-24 | Staplin sample masses; contaminant list; *Caelestites* and *Clausisphaera* dimensions | §23 |
| V-25 | Palik filament dimensions and provenance route | §24 |
| V-26 | Timofejev preparation sequence and the six taxa | §24 |
| V-27 | Van Landingham 1965: masses, plates, figures, species names | §25–26 |
| V-28 | Nagy 1975 bibliographic details and the three closing quotations | §26 |
| V-29 | Pflug 1984 ISBN, page range, and technical details | §26–27 |
| V-30 | Hoover et al. 1986: 2200 Å half-width (500 Å), 60/40 mix, peaks | §27 |
| V-31 | Wickramasinghe et al. 2010: arXiv id, balloon altitude, sphere size | §27 |
| V-32 | Hoover 2011: δ¹³C ≈ +60 ‰; FE-SEM/EDS claim claims | §28 |
| V-33 | Polonnaruwa 2012: date, frustule identifications, red rain linkage | §28 |
| V-34 | Hoover 2020 atlas: plate count, years, plates 30–31 contents | §29 |
| V-35 | All Structures A–H specimen lists and NWA catalogue numbers | §30–32 |

---

## 9. Build/consistency rules for the text-edit pass

- Prefer **"the manuscript says X; the source says Y"** over silent correction. Every D-item is either reconciled with a footnote or attributed.
- Preserve German and French quotations in both languages; do not delete the original-language block when adding a translation.
- Preserve every numeral with its units and significant figures; do not round.
- Do not add any fact, date, name, or figure not present in the manuscript or in a verified source.
- Maintain the author's own hedge vocabulary: "may," "appears," "provisionally," "to my knowledge," "I invite the reader."
- Where the author addresses the reader directly ("Judge for yourself"), keep it — it is the book's method, not editorialising.
- *Pass 2 additions:* (1) never edit **inside** a quotation: use `[sic]` or a footnote (D-13, T-table row L2090); (2) after any edit, re-run the Summary-quotation check (6.5) and re-check the TOC anchors (X-2: 314 links, one broken); (3) refer to places by quoted string, not by line number, once the file has changed; (4) where an A-item proposes wording, it is a draft for the author's approval, not an instruction; (5) keep ` --- ` (never `—`) and `_italic_` / `**bold**` in the manuscript.

---

## 10. One-page summary for the text-edit pass

*Pass 2 amendments are in italics.*

1. Fix **T-table** items (use the **Pass 2 table**, §5) and **G-1 – G-11** first; they are mechanical. *G-1, G-2, G-5 and G-6 need nothing; G-3 is closed.*
2. Resolve **Q-1** and **Q-2** in Section 1; retain **Q-3**'s removal. *Use the Q-1 table in §11.5; answer Q-4 to Q-10 with the author first.*
3. ~~Insert continuity tokens at **C-1 – C-8**; do not invent text.~~ *No tokens: C-1 to C-7 were paste artifacts. Resolve **C-8** (X-1) and tidy **C-9**.*
4. Apply **D-1 – D-22**, each as a footnote or attributed correction. *Follow the disposition table in §4: four are closed (D-12, D-14, D-15, D-18), two are already done (D-19, D-20), D-22 is corrected.*
5. Run the **V-checklist** against sources; anything unverifiable is footnoted as such, not deleted. *Use the kit in §8.*
6. Read **§6** (and 6.5) again before any cut: if a passage is listed there, the cut fails review.
7. Apply **R-1 – R-7**; these are the difference between a partisan book and a credible one. *Add R-8 to R-11.*
8. *New:* work through the **A-items** in the order given in "Pass 2 at a glance".
9. Return a disposition table.

## 11. Second-pass findings (new)

*Status marks: ✔ verified in Pass 2 (source named) · ○ not verified. Proposed wording is a draft for the author's approval, never an instruction. Line numbers are for commit `8096d25`.*

### 11.1 Concordance: Pass 1 `§n` → manuscript lines (approximate)

The 32 Pass 1 sections were paste chunks, not stable boundaries; this table is reconstructed from what each Pass 1 item names. Use it to find your way, then search by quoted string.

| Pass 1 | What it names | Manuscript |
|---|---|---|
| §1–2 | Method, four tests, sponge larvae, Weinland dating | Introduction, L332–448 |
| §3–4 | Biot; Chladni (two parts) | L455–484; L485–574 |
| §5 | Wöhler | L593–610 |
| §6–7 | Orgueil dossier (Cloëz); Daubrée *Complément* | L685–710; L711–734 |
| §8 | Haidinger (Knyahinya) | L765–790 |
| §10–11 | Helmholtz and preface; W. Thomson; Cohn | L791–834; L835–862; L863–894 |
| §12 | A. Thomson (Plymouth) | L967–998 |
| §13–14 | Gümbel 1875; Mohr; Smith | L895–922; L923–942; L943–966 |
| §15 | Flight; Hahn 1880 | L999–1042; L1083–1106 |
| §16–17 | Gümbel 1878; Rzehak / *Das Ausland* | L1043–1072; L1135–1254 |
| §18–19 | Weinland 1882; Vogt | L1305–1330; L1331–1400 |
| §20 | Arrhenius; Kirkpatrick | L1401–1438; L1439–1472 |
| §21–22 | Claus & Nagy; Fitch, Schwarcz & Anders | L1473–1524; L1525–1604 |
| §23–24 | Staplin; Palik; Timofejev | L1605–1666; L1667–1699; L1700–1755 |
| §25–26 | Van Landingham (2); Nagy 1975 | L1756–1891; L1892–1927 |
| §26–27 | Pflug; Hoover et al. 1986; Wickramasinghe 2010 | L1928–1967; L1968–1997; L1998–2025 |
| §28–29 | Hoover 2011; Wickramasinghe 2013; Hoover 2020 | L2026–2067; L2068–2109 |
| §30 | Summary; Structures A–H | L2110–2148; L2155–2208 |
| §31–32 | Carbonaceous and non-carbonaceous entries; Appendix | L2209–2380; L2381–2517 |

(Not named by any Pass 1 `§`: Berzelius L575–592, Flammarion L611–628, Rose L629–684, Richter L735–764, Weinland 1881 L1107–1134, Karsten L1255–1304.)

### 11.2 The argument in four tiers

Give every sentence of the Introduction and of "The Additional Evidence" a tier, and let no Tier 3 or 4 sentence rest on a Tier 1 source alone (that is the A-1 error).

1. **Tier 1 — established by the book's own sources:** the carbonaceous stones contain extraterrestrial organic matter (Summary, conclusion 1, L2136).
2. **Tier 2 — conceded by critics:** the carbonaceous stones contain organized microscopic structures of extraterrestrial origin whose interpretation is contested (Fitch, Schwarcz & Anders 1962; Summary, conclusion 4, L2139).
3. **Tier 3 — the thesis, "arguable, never demonstrated":** some of those structures, and the forms in the author's thin sections, are mineralized remains of organisms.
4. **Tier 4 — speculation, to be labelled as such:** taxonomic affinity (sponge, foraminifer, radiolarian, coral), function ("siphon", "food particles"), mode of preservation ("rapid permineralization"), origin and age, panspermia.

### 11.3 A-items: argument calibration

**A-1 — The nitrogen argument says more in the Introduction than in the book's own Assessment.** *Where:* L358 ("a fact that **clearly demonstrates** that these structures cannot be modern contamination as any biologist would know --- and are **extremely ancient**") against L2040 (Hoover 2011 Assessment: the argument "excludes modern contaminants, yet cannot distinguish a genuinely ancient (but terrestrial, post-fall) fossilized contaminant ... permineralized ancient filaments would themselves be nitrogen-poor by Hoover's own calibration curve"). *Also:* the nitrogen test was run on freshly fractured Orgueil, Alais and Ivuna interiors (L2036), not on the thin sections photographed here; and thin-section mounting epoxies contain nitrogen ○, so a nitrogen reading on a mounted section needs a blank. *Why it matters:* it is the Introduction's one appeal to age, and the book refutes it 1,700 lines later. *Draft:* "Hoover's paper reports very low or undetectable nitrogen in the structures he examined in Orgueil and other CI1 stones, which argues against recent biological contamination, since a modern organism would be nitrogen-rich. It does not by itself show great age, because an ancient terrestrial contaminant would also be nitrogen-poor, and it was measured on freshly fractured stones, not on the thin sections photographed here. That is why this book asks for further tests."

**A-2 — The Introduction's lead quotation of Berzelius is looser than the book's own translation.** *Where:* L364 renders the question as "could possibly provide a clue about the **existence of organic life** on other celestial bodies?"; the Berzelius entry (L603) says "a hint regarding the presence of **organic structures** on other celestial bodies"; the Nagy entry (L1918) says "a hint of the existence of **organic bodies** in other worlds". The original ✔ (author's transcription, `uber-meteorsteine`): "Gibt dies möglicherweise einen Wink über die Gegenwart **organischer Gebilde** auf anderen Weltkörpern?" — *Gebilde* is "formations, structures", not "life". *Fix:* one faithful rendering in all three places (the L603 wording is already striking and cannot be called leading). Quote the German in the Introduction if you like.

**A-3 — Test one's universal invites a one-citation rebuttal.** *Where:* L386: "I searched the literature for such an experiment with photographic proof. I found claims --- but no photographs." *Prior art a critic will cite:* Garcia-Ruiz et al., *Science* 302, 1194–1197 (2003) ✔ (silica–carbonate "biomorphs": "abiotic and morphologically complex microstructures that are identical to currently accepted biogenic materials can be synthesized inorganically"; noncrystallographic, curved, helical, filament-like forms), which the authors themselves compare with the reported Warrawoona (Apex) chert microfossils, the case Brasier et al. 2002 ✔ had just reopened; and chondrule-analogue melt-and-cool experiments that reproduce porphyritic, barred and radial textures ○. *Fix:* scope the sentence and name the nearest prior art, then say what it does **not** reproduce (e.g. for Structure A: bilateral symmetry, radial alignment to a single point, transverse structures confined to one region, L2161). Keep the invitation ("I invite the reader to lay them beside mine"). *Draft:* "I know of no experiment, with photographs, that reproduces the combination of features listed under Structure A. The nearest prior art, silica–carbonate biomorphs (Garcia-Ruiz et al. 2003), makes filaments, helices and sheets; it does not make [features]. If such sections exist, I would like to see them."

**A-4 — Test four's exemplars are the weakest ones for the argument it makes.** *Where:* L392: "The interiors I will show you --- of stones like Saratov and Knyahinya". Both are **ordinary** chondrites of petrologic types **4 and 5** ✔ (Saratov L4, fall 1918; Knyahinya L/LL5, fall 1866): the class for which the Summary concedes Vogt's reading (L2124), and stones of those types were heated on the parent body (A-7). Also: "organizational complexity" is undefined (define it by a measurable feature set); the "to my knowledge" hedge is right, keep it; "1-3 mm." for the fusion crust needs a measurement source (V-36). *Fix:* use carbonaceous falls as the exemplars (Allende, Murchison, Moss, Kainsaz), or say why Saratov and Knyahinya are used.

**A-5 — Say which docket each Structure belongs to.** The Summary concedes Vogt for ordinary chondrites (L2124: Vogt's refutation "applies to Hahn's reading of the ordinary chondrites ... It does not address the carbonaceous meteorites") and puts the real structures in Orgueil, Alais, Ivuna, Mighei, Murchison and Allende (L2139). The Additional Evidence then makes its strongest claims in ordinary chondrites ("Of all the meteorites presented, thin sections of Saratov appear the most fossiliferous", L2305; Structures C–E). *Fix:* a preamble sentence at L2151, e.g. "The structures below are presented in two dockets. In the carbonaceous stones the organic chemistry and the structures lie in the same rock. In the ordinary chondrites the structures are the ones Hahn claimed and Vogt answered with chondrule mineralogy; they are offered as observations toward the cumulative case, and the discriminating tests of E-2 and E-5 apply first there." (Q-4.)

**A-6 — Show fall or find, petrologic type and weathering for every stone.** Of the stones checked in Pass 2 (§11.6): Kainsaz, Moss, Saratov and Knyahinya are observed **falls**; Julesburg (found 1983, L3.6, W1.5), Korra Korrabes (found 1996, H3), Moorabie (found 1965, L3) and Dar al Gani 1040 (CV3, central Libya) are **finds**, and every "Northwest Africa" stone is a find by Meteoritical Bulletin convention ○. Of the five ordinary chondrites checked (Knyahinya, Saratov, Julesburg, Korra Korrabes, Moorabie), the **three type-3 stones are finds** and the **two falls are petrologic types 4 and 5**: the least-metamorphosed ordinary chondrites in the catalogue are the ones with unknown terrestrial history, and the ones with a documented fall have been heated on the parent body (A-7). The carbonaceous falls (Moss and Kainsaz ✔; Allende and Murchison ○) are the best evidence base on both counts, but their entries are among the shortest (Murchison gives an album link and no individual image, L2227). A "brownish-yellow" colour is recorded in 11 entries (L2215, 2221, 2227, 2245, 2293, 2299, 2305, 2311, 2329, 2335, 2365), including falls; it is commonly attributed to oxidation of iron-bearing phases. *Fix:* add the columns of E-3; lead with falls; say what the stain is and where it sits relative to the forms; for finds, say which morphotypes are *also* seen in falls (the book's own "partial answer" to the custody problem, L2145, currently an assertion).

**A-7 — Thermal ceiling per class, and the missing origin scenario.** *(a) Heat.* The book's heat argument has two parts: atmospheric entry (Test four; Daubrée; fusion crust), which is strong, and parent-body heating, argued only for CI/CM interiors ("not ... higher than approximately 200° C", Claus & Nagy, L1483; Summary, conclusion 3, L2138). Allende (CV3), Saratov (L4), Knyahinya (L/LL5) and the type-3 ordinary chondrites fall outside that evidence. Petrologic types 4–6 record parent-body thermal metamorphism commonly put at several hundred °C ○ (Huss, Rubin & Grossman 2006, in *Meteorites and the Early Solar System II*). *Fix:* a petrologic-type column; the book's own mineral-replacement defense (L410: forms preserved as mineral need not retain organic matter) is available, and it carries a *testable corollary*: if recrystallization erases fine structure, form clarity should fall with petrologic type. The author can check that on existing slides (E-4). *(b) Origin.* The manuscript never says when or where the organisms lived (Q-5). Chondrite components are ~4.56 Gyr old and the chondrite parent bodies are primitive; the Earth groups the forms are compared with (sponges, foraminifera, radiolarians, corals) are, on current evidence, no older than roughly a billion years ○. A hostile reader will fill that gap with "impossible timeline". *Fix:* a short paragraph stating which scenario the book entertains (parent-body aqueous period; import by panspermia; ejecta from living worlds), what each implies for a primitive stone, and that the Structure letters are the primary names, with "resembles X" as a secondary, explicitly morphological, remark.

**A-8 — Scale, and the "soft-bodied larvae" question (Q-2).** The anchor analogy (nummulites, "coin-sized", L382) is millimetres to centimetres; the forms' sizes are never given. Matched-scale precedents exist and answer the preservation objection: phosphatized 3-D algae and animal embryos of the Doushantuo Formation (Xiao, Zhang & Knoll, *Nature* 391, 553–558, 1998 ✔; cells 8–18 µm, globular embryos, ~570 Myr); Orsten-type phosphatized Cambrian larvae ○; silicified microbiotas such as the Gunflint chert ○. Cite one or two, give the µm range per Structure, and use such images as the "terrestrial twins at matched scale" (Figures notes).

**A-9 — Separate observation from interpretation in Structures A–H.** Examples: "it appears to be some kind of rooting point or even to be like the siphon or pump that might ingest food from the external environment" (L2161); "seem to be other structures or food particles circulating at the time of preservation; dark patches may represent ingested material or symbiotic associations preserved _in situ_" (L2167); "Perfect spherical preservation alongside delicate extensions argues for rapid permineralization" (L2197); "The 90-180 degree curvature of extensions **argues against simple crystal growth**, which typically follows lattice-determined angles" (L2185; curved fibres occur in some abiotic minerals, so say "is not what faceted growth gives, and curved fibrous or skeletal growth must be excluded"). *Template per Structure, keeping every existing hedge:* **Observation** (what, where, which images) · **Measurements** (µm range; n forms in m slides; stones; fall or find) · **Alternatives considered** (at least one abiotic alternative, by name) · **Interpretation** (Tier 3 or 4, tentative) · **What would test it**. L2173 (Structure C) also lacks its final period.

**A-10 — Name the null hypotheses.** The sixth conclusion ("unexhausted by every null hypothesis thus far administered to them", L2141) is only as strong as the list of nulls actually administered. §11.4 supplies the ledger; Brasier's yardstick (R-8) is the standard to meet.

**A-11 — Census the standard components and show the residual.** Classify every inclusion above a size threshold, in a sample of slides (at least three falls), in a fixed scheme (the chondrule textural types of Gooding & Keil 1981 ✔ — POP, PO, PP, BO, RP, GOP, C, M — plus CAI, AOA, lithic clast, mineral fragment, matrix aggregate, "unclassified"), with two independent classifiers, one a meteoriticist. Report the unclassified residual and test whether Structures A–H are concentrated in it. Baseline ✔: in >1,600 chondrules of 12 unequilibrated H, L and LL chondrites, POP ≈ 47–52 %, PO 15–27 %, PP 9–11 %, BO 3–4 %, RP 7–9 %, GOP 2–5 %, C 3–5 %, M ≤ 1 %; BO and RP each < 10 %. *Orphan morphologies* — forms outside the standard inventory — are the strongest quantitative claim the author can make from existing images.

**A-12 — Put numbers behind "recurring".** The cumulative claim (L443: "many forms, in many stones, recurring in consistent patterns") has no counts. From the text itself: Structure A is named in 4 stones (Allende, NWA 5930, NWA 2224, NWA 3118; L2161, 2277, 2283); B in 6 (NWA 2892, DaG 1040, NWA 5930, Selma, NWA 2224, Saratov; L2167); C in 3 (Saratov, Knyahinya, Borkut; L2173); D in 7 (L2179); E in 1 (NWA 2892, plus Hahn's Knyahinya figure; L2185); F in "numerous" unnamed stones (L2191); **G (L2197) and H (L2203) are single specimens in one stone each**. Present G and H as illustrations, not as evidence of recurrence; give an occurrence matrix (morphotype × stone × fall/find × type) and the **negative** results (slides, among the 136, where none was found).

**A-13 — Hoover 2020 Assessment: register, and the 2011 reception sentence.** *Register:* L2104 contains a sentence fragment ("However, as this is a criticism laid at the current state of the highly hierarchical, grant oriented science, not of the efforts of the researcher ..."), an exclamation ("and proves it to be otherwise!") and "has of course encountered only antipathy"; everything else in the Assessments is measured (R-10). *Facts:* "Hoover's prior claims ... met, in 2011, an unusually emphatic rejection --- not on the morphological details, but on chain of custody and contamination" is imprecise. A statement from Paul Hertz, chief scientist in NASA's science division, questioned claims that had not been peer-reviewed, and NASA said Hoover had not told the agency he had submitted the paper to the *Journal of Cosmology* after another journal declined it (CBS News, 8 March 2011 ✔). ABC News the same day reported Mr Pilcher saying that the stones had fallen 100 to 200 years ago and been heavily handled by humans, "so you would expect to find microbes in these meteorites" ✔. *Draft:* "...met, in 2011, an unusually emphatic rejection, directed chiefly at the venue (NASA stated that the claims had not been peer-reviewed) and at contamination through two centuries of handling." Keep the verdict ("at best, exactly what Hahn's sections showed").

**A-14 — Make ALH84001 an asset.** L366: "a story told everywhere, then explained away, and filed away" is a flourish, and carries no reference. Suggest "contested" and cite McKay et al. 1996 ○; then use the case where it works for the book: ALH84001 is the precedent for assessing *several* lines of evidence together, and the "Ladder of Life Detection" (Neveu et al. 2018 ✔) places cell-like morphology on a low rung beside complex organics and specific biomarkers. Saying so converts "morphology alone proves nothing" (the book's own position) into a plan: which higher rungs the proposed tests (E-7) would climb.

**A-15 — Promise versus delivery.** L438–441 promises two parts and, in the second, "my gigapixel photomicrographs of 136 thin sections, paired plane-light and cross-polarized views, placed beside their terrestrial fossil counterparts, including modern sponges, their larvae, and other living builders of mineral architecture". The Additional Evidence treats 26 stones in the body and lists 18 more in the Appendix (43 distinct, because NWA 7171 occurs twice) as links, with no embedded paired panels and no sponge or larva comparison. Either narrow the promise ("a selection") or add the panels. L414 "The Implications part (still in preparation)" and L1521 "the reception-history chapter" point to parts that do not exist (X-1).

**A-16 — Catalogue-entry hygiene.** NWA 7171 is a body entry (L2361) **and** an Appendix entry (L2481): say whether these are different slides. "perhaps in an initially liquid or semi-liquid state" (L2293, 2299, 2305) describes *history* inside an observation, and is how a petrologist describes chondrule and impact-melt textures: it states the alternative for you; describe the observed contact relationships instead. For Moorabie (L2317) see C-9. "Fossils are well persevered" (L2293, 2305, 2317) asserts preservation quality as a fact in the description; move to interpretation.

### 11.4 Null-hypothesis ledger

| Null hypothesis | What it predicts | Observation that discriminates | In the book now | Action |
|---|---|---|---|---|
| Chondrule, CAI, AOA textures (POP/PO/PP/BO/RP/GOP/C; "amoeboid" aggregates; rims) | Round to irregular bodies with standard internal textures; radial or barred patterns in a minority | Component census (A-11); forms outside the inventory | Vogt's reading conceded for ordinary chondrites (L2124); not administered to the author's own forms | Census; petrologist review |
| Skeletal, hopper or dendritic olivine; poikilitic growth; spherulites and radial crystal fans | Uniform or smoothly varying extinction; branching aligned to one point | Rotation test (E-2); EBSD; 3-D | Structure A text concedes optical continuity does not discriminate (L2161) | E-2 for A and F |
| Fracture- and cleavage-controlled aqueous alteration (e.g. serpentine "mesh" texture, Fe-rich veins in olivine) | Networks and "channels" that follow fractures; compositional contrast along them | Do the "maze" and "transverse structures" follow fractures or cleavage? EDS/Raman maps | Not addressed (the language at L2161 is how such networks read) | Petrologist review |
| Fine-grained or metal–sulfide rims on chondrules | Dark "membranous layers" around some bodies (L2305) | Composition (EDS); present around every chondrule or only around "fossils"? | Not addressed | Census (A-11) |
| Fragmentation and sectioning geometry | Non-circular profiles from broken chondrules and oblique cuts | Profile aspect-ratio distribution against a known population | Structure C text already allows oblique sectioning (L2173) | Keep and quantify |
| Terrestrial weathering of finds | Brown–yellow staining; oxide/carbonate/sulfate veins; desert-derived organics | Falls vs finds; W-grade; forms in W0–W1 falls | Not addressed (A-6) | Specimen table (E-3) |
| Preparation and imaging artefacts | Plucking pits, bubbles, lapidary debris, stitching seams, stacking halos | Same crop on a duplicate slide; unstitched frames; reflected light | Reflected-light pre-sectioning image for NWA 2224 (L2263) | E-10, E-11 |
| Terrestrial contamination of the stone (before the bench) | Forms in cracks, near the surface or in the matrix; modern or old | Forms inside olivine interiors sealed from the crust; promptly collected falls; the Orgueil-tampering lesson | Bench contamination excluded optically (L356); earlier contamination acknowledged (L356, L358) | R-4, R-9 |
| Pareidolia ("training of the sense of sight", Kirkpatrick, L2145) | Agreement collapses under blind classification | Blinded classification against controls (E-6) | The book's own cautionary tale | E-6 |
| Abiotic self-organization (silica–carbonate biomorphs; chemical gardens; Liesegang banding) | Curved, helical, lamellar, banded forms | Does it make chambered, bilateral, radially aligned forms? Attempt to reproduce (Test one) | Test one invites the reader (L386); A-3 | Name Garcia-Ruiz et al. 2003 |
| Impact spherules and melt droplets | Spherical glass or crystalline droplets | Compare lunar-meteorite spherules (the author already does, L2191) | Distinguished for Structure F and Moorabie (L2191, L2317) | Keep |

### 11.5 Q-1 table: what the manuscript already says about optical behaviour

(a) = optical continuity with the host (uniform extinction across the form); (b) = optical boundaries that follow the form's own structure.

| Where | What is said | Reads as |
|---|---|---|
| Structure A (L2161) | "extinguish uniformly, indicating optical continuity across the region"; "Optical continuity _alone_ does not distinguish these from an abiotic single crystal with skeletal or radial growth" | **(a)** |
| NWA 2892 — Structures B, D, E (L2335) | "Cross polarized light analysis shows clear boundaries between the individual specimens ... The optical boundaries follow the form's own inner structure." | **(b)**, stated for the slide, not per Structure |
| Structure F (L2191) | "highly segmented in a spoke like radial pattern; as if each section is a chamber" | (b)-like; **also what a radial crystal fan gives** (E-2) |
| NWA 5930 (L2283) | "color changes are determined by what appear to be segmented compartments within the inclusions" | (b)-like |
| NWA 3118 (L2277) | "chambered structures as confirmed in cross polarized light" | (b)-like |
| Dar al Gani 1040 (L2257) | "numerous small compartments giving a rainbow of colors, while others having entire sections and compartments with similar types of polarization" | mixed (a) and (b) |
| NWA 11344 (L2353) | "dark structured inclusions are extinguished in cross polarized light" | dark in XPL: isotropic or opaque; needs reflected light |
| Structures C, D, E (own entry), G, H; Kainsaz, Moss, Murchison, Allende, NWA 6445, 8345, Calama 005 | colours or nothing | **not stated** |

*Draft for Test three (L390), keeping the tension explicit as R-1 demands:* "Of the classes examined so far, Structure A shows optical continuity across its interior, so the case for it rests on morphology; the forms in Northwest Africa 2892 show optical boundaries that follow their own inner structure; Structure F shows radial segmentation that must be separated from radial crystal growth (see the rotation series); for the remaining classes the optical behaviour has not yet been recorded."

### 11.6 Specimen table (verified rows) and what is still to fill

| Stone (entry line) | Class / type | Fall or find | Year | Source |
|---|---|---|---|---|
| Kainsaz (L2211) | CO3.2 | **fall** | 13 Sep 1937 | ✔ Wikipedia, "Kainsaz meteorite" |
| Moss (L2217) | CO3.6 | **fall** | 14 Jul 2006 | ✔ Wikipedia, "Moss meteorite" |
| Saratov (L2301) | L4 | **fall** | 6 Sep 1918 | ✔ mindat (Catalogue of Meteorites data) |
| Knyahinya (L2289) | L/LL5 | **fall** | 9 Jun 1866 | ✔ wiki.meteoritica.pl |
| Julesburg (L2295) | L3.6 (S3, W1.5) | **find** ("Observed fall: No"; 57.9 kg; found in a landfill) | 1983 | ✔ Meteoritical Bulletin (`lpi.usra.edu/meteor/?code=12208`), mindat |
| Korra Korrabes (L2307) | H3 | **find** (more weathered pieces recovered since 2000) | 1996 | ✔ ASU Buseck Center; meteoritestudies.com |
| Moorabie (L2313) | L3 (L3.6 / L3.8; S4–5) | **find** | 1965 | ✔ turnstone.ca; uk.wikipedia |
| Dar al Gani 1040 (L2253) | CV3 | **find** (central Libya; weathered metal stains the matrix brown) | n/a | ✔ *Meteorite Times* |
| Allende (L2229); Murchison (L2223) | CV3; CM2 | falls (both 1969) | 1969 | ○ textbook; confirm in the Bulletin |

**Still to fill** (Meteoritical Bulletin, `https://www.lpi.usra.edu/meteor/metbull.php`, search by name; prefer it to secondary sources): NWA 6445, 8345, 2224, 3118, 5930 (carbonaceous); Calama 005; NWA 7302, 12692, 2892, 4910, 7859, 11344, 10669, 7171, 8773, 4723; and, named only inside Structures A–D, Selma, Borkut, Santa Vitória do Palmar, Clarendon, NWA 2097, NWA 4126; plus the 18 Appendix stones (Aba Panu, NWA 960, 8038, 5239, 2086, 12590, 801, 10214, 4560, 11038, 6211, Chug Chug 009, NWA 5910, 5677, 7171, 12009, 5205, 4216). Columns to carry into the text (E-3): classification and petrologic type; fall or find and year; weathering grade (W0–W6); shock stage; supplier (IMCA dealer or institution); section thickness; number of sections.

### 11.7 Verified leads (updates the carried-forward "Counterarguments" list)

1. **Orgueil tampering (C-8, R-9, X-1).** Anders, Cavaillé, A. DuFresne, E. R. DuFresne, Fitch & Hayatsu, "Contaminated meteorite", *Science* 146 (27 Nov 1964) ✔ ([NTRS 65A11314](https://ntrs.nasa.gov/citations/19650028610); [JSTOR](https://www.jstor.org/stable/1713934); Europe PMC MED/17832241; pages 1157–1161 ○). Abstract ✔: "One stone of the Orgueil meteorite shower contains an assortment of biogenic materials: coal fragments, seed capsules of the reed *Juncus conglomeratus*, other plant fragments, and an optically active, water-soluble protein material resembling collagen-derived glues. This sample seems to have been accidentally or deliberately contaminated shortly after the fall of the meteorite in 1864." The stone is held by the Musée d'Histoire Naturelle at **Montauban** (obtained 13 August 1962; catalogued No. 9419, said to have fallen near Peillerot and given to the museum between 27 May and 12 June 1864; kept in a sealed glass jar from 1864 until spring 1962) ✔. *Draft replacement for the L1521 deferral:* "The tampered stone reported in 1964 (Anders et al.) is a Montauban Museum specimen; Claus and Nagy name the American Museum of Natural History and the U.S. National Museum as the sources of theirs. Whether those samples descend from Montauban stones their paper does not say, and it should be traced; until it is, every physical claim in this field must carry its provenance with it."
2. **Replication across falls.** Nagy, Claus & Hennessy, *Nature* 193, 1129 (1962) ✔ (page and text excerpt): "both Tonk and Alais contain organized elements identical to those in Orgueil and Ivuna", which "renders most unlikely the possibility that the organized elements are contaminations by identical micro-organisms from the locations of the falls"; "nearly two dozen morphologically distinct types". The series cites it in the Timofejev and Van Landingham entries (L1742, L1840) but not in the Claus & Nagy entry or the Summary; adding the Tonk and Alais extension there would strengthen the convergence-across-falls argument (Summary, L2126). Title ○.
3. **Contamination and the critics' side.** Fitch, Schwarcz & Anders, *Nature* 193, 1123–1125 (1962) ✔ (already in the book). Anders & Fitch, *Science* 138 (1962) ○ (editor's memory).
4. **Standards of evidence.** Brasier et al., "Questioning the evidence for Earth's oldest fossils", *Nature* 416, 76–81 (2002) ✔; the opposing paper, Schopf et al., *Nature* 416, 73–76 ○. Neveu et al., "The Ladder of Life Detection", *Astrobiology* 18 (2018), doi 10.1089/ast.2017.1773 ✔ (volume and pages ○). McKay et al., *Science* 273, 924–930 (1996) ○.
5. **Abiotic mimicry.** Garcia-Ruiz et al., *Science* 302, 1194–1197 (2003), doi 10.1126/science.1090163 ✔. Chondrule textures: Gooding & Keil, *Meteoritics* 16, 17–43 (1981) ✔ (numbers in A-11).
6. **Preservation precedents.** Xiao, Zhang & Knoll, *Nature* 391, 553–558 (1998) ✔.
7. **Reception of Hoover 2011.** CBS News, "NASA skeptical of meteorite alien life claim" (8 Mar 2011) ✔; ABC News, "NASA shoots down alien fossil claims" (8 Mar 2011) ✔ (A-13).
8. **Fusion crust.** Genge & Grady, *Meteoritics & Planetary Science* 34, 341–356 (1999), doi 10.1111/j.1945-5100.1999.tb01344.x ✔ (V-36).
9. **VanLandingham 1965** (the carried-forward "to verify" item): the *Nature* record gives "VANLANDINGHAM, S. Evidence for Microfossils in the Alais and Orgueil Carbonaceous Meteorites. *Nature* 208, 947–948 (1965)" ✔: author, title and DOI match the manuscript heading (L1756).

### 11.8 X-items: cross-reference and consistency

- **X-1 — Forward references to things that do not exist.** L1521 ("the reception-history chapter"), L1351 ("should be noted in the reception history"), L1381 ("The publication status of this second memoir should be traced"), L414 ("The Implications part (still in preparation)"). Either write the chapters, or resolve each in place; L1521 can be resolved now (§11.7, item 1). L1381 (Vogt and Monnier's second memoir, Institut National Genevois, 13 Dec 1881) needs a source check ○ (`Karl-Christoph-Vogt`).
- **X-2 — One broken TOC anchor.** TOC line 127 reads `[1880 - The Meteorite (Chondrite) and its Organisms-UND-IHRE-ORGANISMEN) by Otto Hahn](#1880---the-meteorite-chondrite-and-its-organisms-und-ihre-organismen-by-otto-hahn)`; the heading (L1083) renders as "1880 - The Meteorite (Chondrite) and its Organisms by Otto Hahn", so the anchor should be `#1880---the-meteorite-chondrite-and-its-organisms-by-otto-hahn`. Corrected line: `    - [1880 - The Meteorite (Chondrite) and its Organisms by Otto Hahn](#1880---the-meteorite-chondrite-and-its-organisms-by-otto-hahn)`. Checked by computing GitHub-style slugs for all 319 headings: 314 TOC links, 313 resolve. (PR #10 matched counts, not anchors.) The `Julesberg` fix (T-table) will also change the TOC anchor at L294.
- **X-3 — Self-reference.** "this book" occurs on 13 Introduction lines (L336, 340, 358, 368, 384, 388, 392, 400, 406, 410, 416, 443, 445); "this paper" on 20 lines (L7 licence, L443, and 18 in entries); "our paper" ×5 (L635, 1944, 2044 ×2, 2064); "the present work" ×63; "this series" ×27. Many "this paper" in the entries mean the paper under review (e.g. L1519): **keep those**. Suggested policy (Q-8): "this book" in the front matter and Introduction (change L7 and L443), "the present work" for the whole in the entries, "this series" for the sequence of entries. One slip of voice: L679 ("This is the main reason I have included this in this book") uses "I" and "this book" inside a Literature entry; change to "the present work".
- **X-4 — Checked and fine (do not spend time here).** The 44 entries are chronological and the roadmap (L451–453) matches them; the Summary's "forty-four entries" is right; 45 of 48 Summary quotations match entry text verbatim and the other three match the Introduction (L443); "forty-five years" (1916→1961), "twenty-four years" (1986→2010), "thirty-four years" (1986→2020), "one hundred and fifty-six years" (1864→2020), "128 years (counting from ... 1882)" (→2010) and "seventy-four years" (Orgueil 1864→Ivuna 1938; Mighei 1889→1963) are all arithmetically right; the Thomson "probable in the highest degree" and Hartley attributions match their sources; no truncated section; no stray markup; ` --- ` is used throughout.
- **X-5 — Alais 470/670 mg and 1821/1806:** see D-22 and D-3.

### 11.9 E-items: standards and tests for "The Additional Evidence"

**E-1.** Q-1 answers: §11.5.

**E-2 — Rotation test for Test three** (Q-1, A-10; textbook optical mineralogy ○). For each candidate form, photograph the **same crop** in cross-polarized light at six or more stage angles (e.g. 0°, 15°, 30°, 45°, 60°, 75°, 90°). A boundary or segment that is part of the object (wall, septum, chamber) turns with the specimen; the dark extinction cross or brush of a spherulite or radial fan stays aligned with the polarizer directions while the fibres turn. Record, per form, which features turn and which stay. A first-order red (gypsum) plate gives the sign of elongation of "radial spokes". This separates "chambers" (Structure F) from radial crystal growth for modest effort per form, and it is the discriminating version of Test three.

**E-3 — Provenance block per specimen:** name; Meteoritical Bulletin class and petrologic type; fall or find and year; weathering grade and shock stage; supplier and date; section thickness; number of sections; magnification, light, objective NA; stack and stitch method; crop coordinates within the mosaic; scale bar; Flickr (or archival) identifier; terrestrial comparison image and its licence.

**E-4 — Occurrence matrix and trend.** Morphotype × stone × (fall/find) × (petrologic type) × (weathering grade), with counts and **zeros**. Use it to test the two predictions that matter: forms should *not* be confined to W3–W6 finds (A-6), and clarity should fall with petrologic type if recrystallization is erasing them (A-7). Note that chondrule clarity also falls with petrologic type, so the second prediction does not by itself discriminate; the census (E-5) does.

**E-5 — Component census:** A-11.

**E-6 — Blinded classification (Q-10).** Three sets of 30 or more anonymized crops at matched scale and light: (i) the author's forms, chosen by a rule fixed *before* looking (e.g. every inclusion above a size threshold in a random grid cell); (ii) abiotic controls (chondrule textures, serpentine mesh, skeletal olivine, spherulites, silica–carbonate biomorphs ✔, Liesegang banding); (iii) true microfossils in chert and phosphorite, including the radiolarian cherts the book already uses (L2323). At least three micropaleontologists and three petrologists classify each crop (biogenic / abiogenic / undecidable, with confidence). Pre-register the analysis plan; publish crops, ratings, the confusion matrix and agreement statistics (κ).

**E-7 — Instrumental follow-ups** (non-destructive first; **falls first**: Allende, Murchison, Moss, Kainsaz, Saratov) ○. Raman maps (phase identification; D and G carbon bands; Fe-oxyhydroxide weathering products); SEM-BSE and EDS maps (walls versus host); EBSD (single crystal or aggregate); then FIB-SEM tomography (3-D connectivity of "channels" and "chambers"); NanoSIMS or STXM/C-XANES (C and N isotopes, organic functional groups) with a collaborating laboratory. Nitrogen: thin-section epoxy contains nitrogen ○, so use fractured surfaces or a blank mount (A-1).

**E-8 — Matched-scale terrestrial comparison set** (A-8): phosphatized embryos (Doushantuo), silicified microbiotas, radiolarian chert at the same scale bar and light as the meteorite crop; keep the Wikimedia licence lines.

**E-9 — Pre-state what would change your mind.** The Introduction says the case "collapses" if all the forms can be made abiotically (L386). Make that operational: e.g. "If independent petrologists assign more than X % of a class to standard components, or blinded raters cannot separate the class from abiotic controls, the class is withdrawn." Offering this first is the strongest rhetorical move available (R-8).

**E-10 — In-specimen replication.** The NWA 2224 reflected-light image made **before** sectioning (L2263) shows the same forms in a different geometry; do this for other stones, and show **the same form at two depths** (adjacent sections) wherever possible.

**E-11 — Artefact checklist** for every figure caption: plucking pits, epoxy bubbles, lapidary debris, stitching seams, stacking halos, focus-stacking ghosting; give a duplicate-slide or unstitched-frame check for each Structure.

---

# Other Editorial Notes.

*Carried forward from the editorial pass of 1 November 2026 (PR #3) and updated in Pass 2. Items marked **[P2 …]** were re-checked against commit `8096d25`.*

Editor's letter on `full-text-english.md`. Inline queries in the manuscript are HTML comments starting `EDITOR` (invisible when rendered; search the source). **[P2]** There are exactly three, at L390, L404 and L2161. Nothing here changes your conclusions; the aim is to make the case harder to dismiss.

**Status:** the Introduction was edited in depth in the first pass; the Literature section received only the verified fixes listed below. **[P2]** Web checks became possible in Pass 2 for search-result excerpts (direct fetching was blocked), so the leads below are now verified where §11.7 says so. A line-by-line fact-check of the Literature section against the primary sources is still outstanding (see "Pass 2 at a glance"; the kit in §8 makes it a one-sitting job).

## Not yet applied (needs your decision or a TOC change)

- Heading years: Flammarion `1862` vs `(1877 Edition)` (Orgueil fell in 1864; the bridge now says so, but heading and position are unchanged); Rose `1863` vs `1864` (volume year vs. printing year, both defensible; the bridge states both). Applied in the continuity pass: Wöhler is `1858` (Academy session of 11 November 1858), and the "Weinland 1882:" sub-heading is now `1881`. **[P2: Wöhler 1858 (L593) and Weinland 1881 (L1107) are DONE; Flammarion (L611) and Rose (L629) remain OPEN, author decision. The Wöhler paper year is not in the transcription, V-4.]**
- "Julesberg" heading vs. "Julesburg" link text (heading and TOC anchor). **[P2: OPEN; T-table. The Meteoritical Bulletin name is Julesburg ✔.]**
- Kirkpatrick: "1600° C --- just above the melting point of silica" (silica melts near 1700° C; the same entry has Kirkpatrick's own "about 1700° C" furnace run); "aluminium" (British) in an American-English text. **[P2: OPEN; L1453 and L1457.]**
- Arrhenius: heading "Worlds in the Making" is the 1908 English title while the text cites the 1906 Swedish edition. **[P2: OPEN; L1401 and TOC L171; the transcription in `svante-august-arrhenius` should settle the edition ○.]**
- Self-references: Assessments say "this series", "the present work", "this paper"; the Introduction says "this book". **[P2: OPEN; counts and a suggested policy in X-3.]**
- Spelling to check in context: `consequentially` (x2), `Triger`, `portait`, `Seez`; unbalanced parenthesis in `("Feldspat (?")` (Rzehak assessment). **[P2: OPEN; `consequentially` L581 and L1199, `Triger` L695, `portait` L1009, `Seez` L465; the unbalanced parenthesis is at L1167 (L1203 and L1241 are balanced).]**
- Noticed during the emphasis pass (wording left as is): the 1965 *Nature* entry says Alais and Orgueil fell in "1821 and 1864", while the Berzelius entry and the 1965 *Nova Hedwigia* entry give 1806 for Alais; `Compte Rendus` (Orgueil dossier) vs `Comptes rendus` elsewhere; variant spellings `Widmanstätten`/`Widmannstätten`, `Knyahinya`/`Knyahynia`/`Knyahinia`, `Bokkeveld`/`Bokkeveldt`. **[P2: OPEN; D-3 (L1812), G-10 (L691), G-7 with line numbers.]**
- Modern list citations to verify: Vanlandingham 1965 (author/title/DOI), Wainwright et al. 2013 DOI `10.5334/jc.sh` (looks atypical for that journal), Hoover 2011 (volume/pages missing). **[P2: VanLandingham ✔ verified (§11.7, item 9); the Wainwright DOI no longer occurs in the manuscript (CLOSED); Hoover 2011 volume and pages are still missing (OPEN, V-32).]**

## Counterarguments: outline and leads

**[P2]** The leads below were re-checked on the web in Pass 2; verified details, and how to use each, are in §11.7. Status per lead:

1. **Contamination:** Anders & Fitch 1962 (Science 138); Fitch, Schwarcz & Anders 1962 (Nature 193, already in your list); Nagy, Claus & Hennessy 1962 (Nature 193); the 1964 "Contaminated meteorite" report (Anders et al., Science 146) on tampered Orgueil material. **[P2: ✔ the 1964 report (a Montauban stone), Fitch et al., and Nagy–Claus–Hennessy (Tonk and Alais replication); ○ Anders & Fitch 1962. §11.7, items 1–3.]**
2. **Mineral mimicry:** chondrule textural types (Gooding & Keil 1981, Meteoritics 16); chondrule-analog crystallization experiments; silica-carbonate "biomorphs" (Garcia-Ruiz et al. 2003, Science 302); Apex chert (Brasier et al. 2002; Schopf et al. 2002, Nature 416). **[P2: ✔ Gooding & Keil (with the abundance numbers), ✔ Garcia-Ruiz et al., ✔ Brasier et al.; ○ Schopf et al. and the chondrule-analogue experiments. §11.7, items 4–5; A-3, A-11.]**
3. **Pseudofossil precedents already in your text:** Eozoon (Allen Thomson passage); the Hahn / Karsten / Vogt disagreement over the same Knyahinya bodies. **[P2: unchanged.]**
4. **Reception of recent claims:** ALH84001 critiques; Journal of Cosmology's standing; Polonnaruwa claims. **[P2: ✔ the 2011 Hoover reception (CBS and ABC, including the Journal of Cosmology as the venue NASA objected to); ○ ALH84001 critiques; ○ Polonnaruwa reception. A-13, A-14.]**
5. **Standards of evidence:** "ladder of life detection" (Neveu et al. 2018, Astrobiology). **[P2: ✔; R-8, A-14.]**
6. **Tests you can propose:** Raman/FTIR carbon maps on the forms; SEM-EDS element maps; NanoSIMS isotopes; blind classification by independent experts with abiotic controls; release of raw frames. **[P2: expanded into E-2 to E-11.]**
7. **Timeline coherence:** see Q6. **[P2: the "Q6" of the earlier notes no longer exists in the manuscript; see Q-5 and A-7 (b).]**

## Figures: standards for the Flickr photographs

- Numbered figures; each caption gives stone, class/type, fall or find, section ID, scale bar, light (plane or cross-polarized), stack/stitch method, and crop location within the mosaic.
- Pair plane/cross-polarized views from the identical crop; keep an unannotated copy beside every annotated one.
- Replace private `flic.kr/s/...` links with archival DOIs (Flickr as mirror).
- Show terrestrial comparison images at matched scale; keep the Wikimedia license lines.
- **[P2]** Add to each caption: weathering grade, section thickness and supplier (E-3); an artefact check (E-11); where available, the pre-sectioning reflected-light view (E-10). The 128 `flic.kr` links in the manuscript were not tested in Pass 2 (G-3, Q-9).

## Typographic conventions

*Restored in Pass 2 from the notes of 21 December 2026 (commit `fd80457`), which recorded the emphasis pass (PR #9); the section had been left empty. Pass 2 re-verified only the marker syntax (no `*italic*`, no `***`; `_**bold-italic**_` for taxa); the manuscript has not been re-read for each italic.*

Emphasis in `full-text-english.md` follows the Timofejev and VanLandingham (*Nova Hedwigia*) entries and the closing Summary. Only `_italic_`, `**bold**` and `_**bold-italic**_` are used.

- **Italic:** titles of books, periodicals and journals (also short forms such as *Ausland*, and inside quotations); non-English words and Latin phrases in running text; genus and species names everywhere, including inside quotations (higher taxa such as Foraminifera stay roman); a word the sentence turns on, sparingly. Article titles stay in quotation marks; names and honorifics (*Bergrat*) stay roman.
- **Bold:** the lead-in label of an enumerated point (`**First, custody, not competence.**`; for a clause-style point only its key term, as in "First, this is a **consolidating witness**"); paragraph and list-item labels (`**The chondrules.**`, `**Type 1**`, `**1806, Alais**`); and a few key terms or figures per entry (fall date, sample, control, verdict phrase). New taxa in a nomenclature list are bold italic.
- **Headings** carry no emphasis, except journal and book titles in the reference-style (non-link) headings from Claus and Nagy to Pflug; the TOC lines repeat them.
- **Quotations** get no new emphasis other than taxa, Latin phrases and titles, so the Summary quotations keep matching the entry text.
- **Dashes, headings, spelling, voice** *(checked in Pass 2)*: ` --- ` for every dash (never `—`); H1, H4 and H5 headings end with a period, as do the H3 headings of structures and stones, whereas 43 of the 44 literature entry headings (H3) do not; "judgement" (14) and "judgment" (15) are both used (author decision); the Introduction speaks in the first person singular, the entries as "the present work" and "we" (one slip, L679, X-3).

## Revision history

- **Pass 1 (2026-11-01, PR #3):** the Introduction edited in depth; Literature received verified fixes; editor's letter, verdict, questions, counterarguments, figure standards. Several of those sections were removed from the notes later (commit `8693a1e`, 2026-12-22).
- **Pass 1 findings (2026-12-24, commit `16606a1`):** "First-Pass Editorial Findings and Recommendations" (§§0–10) added from a 32-section paste of the manuscript.
- **Pass 2 (2026-12-24, this revision):** notes only; **no manuscript edits**. Added: disposition tables at the head of §§1–5, 7 and 8; D-23; §6.5; R-8 to R-11; Q-4 to Q-10; §11 (concordance, argument tiers, A-1 to A-16, null-hypothesis ledger, Q-1 table, specimen table, verified leads, X-1 to X-5, E-1 to E-11); the verification kit (§8); updated carried-forward notes; restored "Typographic conventions".
