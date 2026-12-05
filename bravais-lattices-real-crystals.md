# The 14 Bravais Lattices — Real Crystals & Illustrations

*Personal research notes · compiled 2026-12-05*

For each of the 14 Bravais lattices I picked a real crystal: its space group is checked, and it has an openly licensed photo on Wikimedia Commons. These notes also cover where to get unit-cell diagrams and the pitfalls I found along the way.

---

## Contents

1. [Quick reference](#quick-reference)
2. [How the 14 lattices are named](#how-the-14-lattices-are-named)
3. [Photo gallery, one per lattice](#photo-gallery)
4. [Structural prototypes (non-photo examples)](#structural-prototypes)
5. [Where to get unit-cell diagrams](#where-to-get-unit-cell-diagrams)
6. [Licensing notes](#licensing-notes)
7. [Pitfalls & caveats](#pitfalls--caveats)
8. [Sources](#sources)

---

## Quick reference

| # | Lattice | Pearson | Photo crystal | Space group | Other examples (structural) |
|---|---|---|---|---|---|
| 1 | Triclinic | **aP** | Kyanite Al₂SiO₅ | P-1 | Cf (high pressure) |
| 2 | Monoclinic primitive | **mP** | Azurite Cu₃(CO₃)₂(OH)₂ | P2₁/c | Baddeleyite ZrO₂ |
| 3 | Monoclinic base-centred | **mC** (mS) | Orthoclase KAlSi₃O₈ / Gypsum | C2/m / I2/a | Tenorite CuO |
| 4 | Orthorhombic primitive | **oP** | Topaz Al₂SiO₄(F,OH)₂ | Pbnm | GeS, SnS, MnP, FeB |
| 5 | Orthorhombic base-centred | **oC** (oS) | Gallium (lab-grown) | Cmce | α-U, black P, solid I₂ |
| 6 | Orthorhombic body-centred | **oI** | Hemimorphite Zn₄Si₂O₇(OH)₂·H₂O | Imm2 | GaAs (>24 GPa) |
| 7 | Orthorhombic face-centred | **oF** | Native α-sulfur | Fddd | — |
| 8 | Tetragonal primitive | **tP** | Cassiterite SnO₂ | P4₂/mnm | Rutile TiO₂, litharge PbO |
| 9 | Tetragonal body-centred | **tI** | Zircon ZrSiO₄ | I4₁/amd | Indium, chalcopyrite |
| 10 | Rhombohedral | **hR** | Calcite CaCO₃ / Bismuth | R-3c / R-3m | α-As, Sb, solid Hg |
| 11 | Hexagonal | **hP** | Beryl Be₃Al₂Si₆O₁₈ | P6/mcc | Mg (hcp), wurtzite ZnS |
| 12 | Cubic primitive | **cP** | Pyrite FeS₂ | Pa-3 | CsCl, α-Po |
| 13 | Cubic body-centred | **cI** | Almandine garnet | Ia-3d | W, α-Fe |
| 14 | Cubic face-centred | **cF** | Halite NaCl / Fluorite CaF₂ | Fm-3m | Cu, Al, Au, diamond |

---

## How the 14 lattices are named

- There are **14 Bravais lattices**. They sit within 6 crystal families, 7 crystal systems, 7 lattice systems, 32 point groups and 230 space groups.
- The **Pearson symbol** is the practical key for matching a material to its lattice:
  - lowercase letter = crystal family: **a**northic (triclinic), **m**onoclinic, **o**rthorhombic, **t**etragonal, **h**exagonal, **c**ubic
  - uppercase letter = centring: **P** primitive, **C/S** base-centred, **I** body-centred, **F** face-centred, **R** rhombohedral
  - the number = atoms per conventional cell, e.g. NaCl is cF8 and α-sulfur is oF128
- **mS = mC** and **oS = oC**. They are equivalent notations; S is the newer IUCr form.
- **Why tetragonal has only tP and tI:** a C-centred tetragonal cell reduces to a smaller P cell, and an F-centred one reduces to I. This is covered in Ashcroft & Mermin, pp. 115–117.
- **Trigonal ≠ rhombohedral.** The trigonal crystal system uses two lattices:
  - **hP** (simple trigonal, shared with hexagonal): space groups 143–145, 147, 149–154, 156–159, 162–165
  - **hR** (rhombohedral): only 7 space groups, R3 (146), R-3 (148), R32 (155), R3m (160), R3c (161), R-3m (166) and R-3c (167)
  - So α-quartz (P3₁21) sits on the **hP** lattice, not hR. An hR example must have a space group that starts with R.

---

## Photo gallery

All files are on Wikimedia Commons. I checked each licence on the file's own page. The images below are thumbnails served by Commons; click through for the file page and full resolution.

### 1 · aP — Triclinic: Kyanite (P-1)

![Kyanite crystal in mica, St Gotthard, Switzerland](https://commons.wikimedia.org/wiki/Special:FilePath/Kyanite-154995.jpg?width=400)

- **File:** [Kyanite-154995.jpg](https://commons.wikimedia.org/wiki/File:Kyanite-154995.jpg). A doubly terminated, about 6 cm crystal in mica from St Gotthard Massif, Ticino, Switzerland.
- **Licence:** CC BY-SA 3.0, Rob Lavinsky / iRocks.com
- **Why it fits:** the cell has three unequal axes and no right angles (α ≈ 90°, β ≈ 101°, γ ≈ 106°), so it is the classic ambient-condition triclinic mineral.

### 2 · mP — Monoclinic primitive: Azurite (P2₁/c)

![Azurite crystals, Bisbee, Arizona](https://commons.wikimedia.org/wiki/Special:FilePath/Azurite-234889.jpg?width=400)

- **File:** [Azurite-234889.jpg](https://commons.wikimedia.org/wiki/File:Azurite-234889.jpg), from Bisbee, Warren District, Arizona
- **Licence:** CC BY-SA 3.0, Rob Lavinsky / iRocks.com
- **Cell:** a = 5.01, b = 5.85, c = 10.35 Å; β = 92.43°

### 3 · mC — Monoclinic base-centred: Orthoclase (C2/m)

![Orthoclase crystal, St Gotthard](https://commons.wikimedia.org/wiki/Special:FilePath/Orthoclase-rh02-36a.jpg?width=400)

- **File:** [Orthoclase-rh02-36a.jpg](https://commons.wikimedia.org/wiki/File:Orthoclase-rh02-36a.jpg), from the St Gotthard pass area, Ticino, Switzerland
- **Licence:** CC BY-SA 3.0, Rob Lavinsky / iRocks.com
- **Alternative:** gypsum, [Gypsum-38078.jpg](https://commons.wikimedia.org/wiki/File:Gypsum-38078.jpg) from Zaragoza, Spain. Wikipedia gives gypsum as **I2/a**. That is the same centred monoclinic lattice as C2/c, just with differently chosen axes.

![Gypsum, Zaragoza, Spain](https://commons.wikimedia.org/wiki/Special:FilePath/Gypsum-38078.jpg?width=300)

### 4 · oP — Orthorhombic primitive: Topaz (Pbnm)

![Topaz crystal, Minas Gerais, Brazil](https://commons.wikimedia.org/wiki/Special:FilePath/Topaz-153562.jpg?width=400)

- **File:** [Topaz-153562.jpg](https://commons.wikimedia.org/wiki/File:Topaz-153562.jpg), from Itinga, Jequitinhonha valley, Minas Gerais, Brazil
- **Licence:** CC BY-SA 3.0, Rob Lavinsky / iRocks.com
- **Note:** Pbnm is a non-standard setting of Pnma (No. 62), so the lattice is still primitive orthorhombic.

### 5 · oC — Orthorhombic base-centred: Gallium (Cmce, oS8)

![Gallium crystals grown from supersaturated solution](https://commons.wikimedia.org/wiki/Special:FilePath/Gallium_crystals_1.JPG?width=400)

- **File:** [Gallium_crystals_1.JPG](https://commons.wikimedia.org/wiki/File:Gallium_crystals_1.JPG). Lab-grown ("home conditions") gallium crystals, 2438 × 1681 px.
- **Licence:** CC BY-SA 4.0, Maxim Bilovitskiy
- **Alternatives:**
  - [Gallium_crystals.jpg](https://commons.wikimedia.org/wiki/File:Gallium_crystals.jpg) (CC BY-SA 3.0)
  - [Gallium bar cracked open…](https://commons.wikimedia.org/wiki/File:Gallium_bar_cracked_open_to_show_crystal_structure.jpg) (CC BY 4.0, Arónel123)
- **Note:** Cmce was formerly written Cmca. α-Ga shares its structure prototype (A_oC8_64_f) with black phosphorus and solid iodine.

### 6 · oI — Orthorhombic body-centred: Hemimorphite (Imm2)

![Hemimorphite, Wenshan Mine, Yunnan, China](https://commons.wikimedia.org/wiki/Special:FilePath/Hemimorphite-223816.jpg?width=400)

- **File:** [Hemimorphite-223816.jpg](https://commons.wikimedia.org/wiki/File:Hemimorphite-223816.jpg), from the Wenshan Mine, Yunnan, China
- **Licence:** CC BY-SA 3.0, Rob Lavinsky / iRocks.com
- **Why this one:** the first round of research only found high-pressure GaAs (stable above about 24 GPa) for oI. Hemimorphite is a common, photogenic mineral at ordinary conditions. Its name refers to its polar (mm2) habit, with the two ends of each crystal differently shaped.

### 7 · oF — Orthorhombic face-centred: Native sulfur (Fddd, oF128)

![Native sulfur crystals, Agrigento, Sicily](https://commons.wikimedia.org/wiki/Special:FilePath/Sulphur-211572.jpg?width=400)

- **File:** [Sulphur-211572.jpg](https://commons.wikimedia.org/wiki/File:Sulphur-211572.jpg), from Agrigento, Sicily (11 × 9.6 × 5.3 cm)
- **Licence:** CC BY-SA 3.0, Rob Lavinsky / iRocks.com
- **Note:** this is α-S₈. Above about 96 °C sulfur converts to β-S₈, which is monoclinic (mP48).

### 8 · tP — Tetragonal primitive: Cassiterite (P4₂/mnm)

![Cassiterite, Viloco Mine, Bolivia](https://commons.wikimedia.org/wiki/Special:FilePath/Cassiterite-19aa.jpg?width=400)

- **File:** [Cassiterite-19aa.jpg](https://commons.wikimedia.org/wiki/File:Cassiterite-19aa.jpg), from the Viloco Mine, La Paz, Bolivia
- **Licence:** CC BY-SA 3.0, Rob Lavinsky / iRocks.com
- **Cell:** a = 4.738, c = 3.187 Å
- **Alternative:** rutile TiO₂ (same space group, rutile structure type), e.g. [Rutile-Hematite-232892.jpg](https://commons.wikimedia.org/wiki/File:Rutile-Hematite-232892.jpg)

### 9 · tI — Tetragonal body-centred: Zircon (I4₁/amd)

![Zircon crystal on calcite, Gilgit, Pakistan](https://commons.wikimedia.org/wiki/Special:FilePath/Zircon-dtn1a.jpg?width=400)

- **File:** [Zircon-dtn1a.jpg](https://commons.wikimedia.org/wiki/File:Zircon-dtn1a.jpg). A cognac-coloured crystal on calcite from Gilgit, Pakistan; the file description notes that the tetragonal form is very evident.
- **Licence:** CC BY-SA 3.0, Rob Lavinsky / iRocks.com

### 10 · hR — Rhombohedral: Calcite (R-3c) / Bismuth (R-3m, hR2)

![Calcite, Leiping Mine, Hunan, China](https://commons.wikimedia.org/wiki/Special:FilePath/Calcite-132001.jpg?width=400)

- **File:** [Calcite-132001.jpg](https://commons.wikimedia.org/wiki/File:Calcite-132001.jpg), from the Leiping Mine, Hunan, China
- **Licence:** CC BY-SA 3.0, Rob Lavinsky / iRocks.com

![Lab-grown bismuth hopper crystal](https://commons.wikimedia.org/wiki/Special:FilePath/Bismuth_crystal_macro.jpg?width=400)

- **File:** [Bismuth_crystal_macro.jpg](https://commons.wikimedia.org/wiki/File:Bismuth_crystal_macro.jpg), a lab-grown hopper crystal about 3.5 cm along the bottom edge, 2272 × 1704 px. The iridescence comes from a thin oxide film.
- **Licence:** CC BY 2.5, Dschwen
- **Alternative:** [Bi-crystal.jpg](https://commons.wikimedia.org/wiki/File:Bi-crystal.jpg) (CC BY-SA 3.0, Alchemist-hp)

### 11 · hP — Hexagonal: Beryl (P6/mcc)

![Aquamarine beryl, Nagar, Pakistan](https://commons.wikimedia.org/wiki/Special:FilePath/Beryl-209736.jpg?width=400)

- **File:** [Beryl-209736.jpg](https://commons.wikimedia.org/wiki/File:Beryl-209736.jpg), variety aquamarine, from Nagar, Hunza Valley, Pakistan
- **Licence:** CC BY-SA 3.0, Rob Lavinsky / iRocks.com
- **High-resolution alternative:** [Beryl-Quartz-Emerald-Zambia-33mm_0889.jpg](https://commons.wikimedia.org/wiki/File:Beryl-Quartz-Emerald-Zambia-33mm_0889.jpg), an emerald from the Kagem mine in Zambia, 2834 × 3045 px

### 12 · cP — Cubic primitive: Pyrite (Pa-3)

![Pyrite cubes, Shangbao mine, Hunan, China](https://commons.wikimedia.org/wiki/Special:FilePath/Pyrite-187513.jpg?width=400)

- **File:** [Pyrite-187513.jpg](https://commons.wikimedia.org/wiki/File:Pyrite-187513.jpg), from the Shangbao pyrite mine, Hunan, China
- **Licence:** CC BY-SA 3.0, Rob Lavinsky / iRocks.com
- **Why not polonium:** α-Po is the only element whose ground state is simple cubic, but it is intensely radioactive, so real photos of it essentially don't exist. CsCl is the textbook compound example; pyrite is the photogenic one.

### 13 · cI — Cubic body-centred: Almandine garnet (Ia-3d)

![Almandine garnet, Russell Garnet mine, Massachusetts](https://commons.wikimedia.org/wiki/Special:FilePath/Almandine-rwad48.jpg?width=400)

- **File:** [Almandine-rwad48.jpg](https://commons.wikimedia.org/wiki/File:Almandine-rwad48.jpg), from the Russell Garnet mine, Massachusetts
- **Licence:** CC BY-SA 3.0, Rob Lavinsky / iRocks.com
- **Note:** bcc metals (W, α-Fe) are the textbook structure, but they don't form display crystals. Every garnet species is Ia-3d.

### 14 · cF — Cubic face-centred: Halite (Fm-3m) / Fluorite (Fm-3m, cF12)

![Halite cubes, Stassfurt, Germany](https://commons.wikimedia.org/wiki/Special:FilePath/Halite-224932.jpg?width=400)

- **File:** [Halite-224932.jpg](https://commons.wikimedia.org/wiki/File:Halite-224932.jpg), from Stassfurt, Saxony-Anhalt, Germany
- **Licence:** CC BY-SA 3.0, Rob Lavinsky / iRocks.com

![Fluorite with pyrite, Huanzala Mine, Peru](https://commons.wikimedia.org/wiki/Special:FilePath/Fluorite-Pyrite-tmu38e.jpg?width=400)

- **File:** [Fluorite-Pyrite-tmu38e.jpg](https://commons.wikimedia.org/wiki/File:Fluorite-Pyrite-tmu38e.jpg), from the Huanzala Mine, Peru, 1699 × 1800 px
- **Licence:** CC BY-SA 3.0, Rob Lavinsky / iRocks.com
- **Bonus:** this one photo shows two lattices, fluorite (cF) and pyrite (cP).

---

## Structural prototypes

These examples come from the peer-reviewed AFLOW Library of Crystallographic Prototypes (Mehl et al., *Comput. Mater. Sci.* 2017; arXiv:1607.02532). They are good for structure diagrams, but most are not practical to photograph.

| Lattice | Prototype | AFLOW label | Space group | Notes |
|---|---|---|---|---|
| aP | Californium | A_aP4_2_aci | P-1 | Only at 30–40 GPa |
| mP | Baddeleyite ZrO₂ | A2B_mP12_14_2e_e | P2₁/c | |
| mC | Tenorite CuO | AB_mC8_15_a_e | C2/c | Formerly AB_mC8_15_c_e |
| oP | GeS / SnS / MnP / FeB | AB_oP8_62_c_c | Pnma | |
| oC | α-U | A_oC4_63_c | Cmcm | |
| oC | α-Ga, black P, I₂ | A_oC8_64_f | Cmce | |
| oI | GaAs (high-P) | AB_oI4_44_a_b | Imm2 | Above about 24 GPa |
| oF | α-S | A_oF128_70_4h | Fddd | |
| tP | Litharge PbO | AB_tP4_129_a_c | P4/nmm | |
| tI | Indium | A_tI2_139_a | I4/mmm | |
| tI | Chalcopyrite CuFeS₂ | ABC2_tI16_122_b_a_d | I-42d | |
| hR | α-As (also Bi, Sb) | A_hR2_166_c | R-3m | Hg is hR1, solid only below −38.83 °C |
| hP | Mg (hcp) | A_hP2_194_c | P6₃/mmc | |
| hP | Wurtzite ZnS | AB_hP4_186_b_b | P6₃mc | |
| cP | α-Po | A_cP1_221_a | Pm-3m | Turns rhombohedral at about 36–54 °C |
| cP | CsCl | AB_cP2_221_b_a | Pm-3m | |
| cI | W (bcc) | A_cI2_229_a | Im-3m | Also α-Fe |
| cF | Cu (fcc) | A_cF4_225_a | Fm-3m | Also Al, Ag, Au, Ni, Pb, Pd, Pt |
| cF | Rock salt NaCl | AB_cF8_225_a_b | Fm-3m | |
| cF | Diamond | A_cF8_227_a | Fd-3m | |

---

## Where to get unit-cell diagrams

**AFLOW Encyclopedia of Crystallographic Prototypes** is the best single source, and it covers all 14 lattices.

- URL pattern: `https://aflow.org/p/<label>`, e.g. https://aflow.org/p/A_cF4_225_a for fcc copper
- Newer pages may add a `-00N` suffix to the label (e.g. `A_cF4_225_a-001`). Use the index pages if a URL 404s.
- Each page has rendered images (a multi-view structure and primitive vs. conventional cell), primitive and basis vectors, Wyckoff positions, a CIF download, and VASP/Quantum ESPRESSO input.
- You can browse by crystal system, space group, Pearson symbol, Strukturbericht designation or element. Two useful index pages:
  - https://aflow.org/prototype-encyclopedia/trigonal_lattice.html
  - https://aflow.org/p/orthorhombic_lattice.html
- **Dead links:** many old `aflowlib.duke.edu/...` URLs now return 404. The live equivalents are on `aflow.org/p/` or `aflowlib.org/p/`.
- **Licence:** AFLOW states none for its images; it only asks that you cite the AFLOW papers. Treat its renders as fine to cite, not as freely licensed.

**Other options (not checked):**
- DoITPoMS Crystallography (University of Cambridge): https://www.doitpoms.ac.uk/tlplib/crystallography3/lattice.php
- Materials Project and the Crystallography Open Database. You can download a CIF and render it yourself in VESTA, which avoids any image-licence question.

---

## Licensing notes

- **Rob Lavinsky collection:** Lavinsky (The Arkenstone / iRocks.com) donated about 35,000 mindat.org photos and about 20,600 iRocks.com photos to Commons. See [Commons:Robert Lavinsky](https://commons.wikimedia.org/wiki/Commons:Robert_Lavinsky) and *Category:Images by Rob Lavinsky*.
- **Credit line:** every Lavinsky file used here is **CC BY-SA 3.0**. Credit it as `Rob Lavinsky, iRocks.com – CC-BY-SA-3.0`.
- **Share-alike:** anything you derive from a CC BY-SA photo must also be released under CC BY-SA.
- **Licences are set per file.** The project page names no blanket licence, so always check each file's own page.
- **Non-Lavinsky files used:**
  - Gallium_crystals_1.JPG: CC BY-SA 4.0, Maxim Bilovitskiy
  - Bismuth_crystal_macro.jpg: CC BY 2.5, Dschwen (attribution only, no share-alike)
- **Resolution:** most Lavinsky files are only 400–800 px wide. For print, prefer:
  - the bismuth photo (2272 px)
  - the gallium photo (2438 px)
  - the fluorite–pyrite photo (1800 px)
  - the Zambian emerald (about 2800 px)

---

## Pitfalls & caveats

- **Trigonal ≠ R.** Many trigonal minerals, e.g. quartz (P3₁21/P3₂21), sit on the **hP** lattice.
- **Alternative cell settings:** gypsum's I2/a and the C2/c setting are the same mC lattice, and topaz's Pbnm is Pnma. The space-group symbol depends on the chosen axes; the lattice type doesn't.
- **Phase matters:** sulfur is oF only as α-S₈ (below about 96 °C); β-S₈ is monoclinic. Tin is cF8 as grey α-Sn but tI4 as white β-Sn.
- **Impractical textbook examples:** Cf and high-pressure GaAs need extreme pressure; α-Po is intensely radioactive; Hg is solid only below −39 °C. For photos, use the replacements in this document.
- **Photos not inspected:** I didn't view the images themselves. The selection is based on each file's Commons description, which names the mineral, locality and size. Eyeball them before final use; some Lavinsky shots are combination specimens, e.g. fluorite with pyrite.
- **How the space groups were checked:** for the photo minerals, against the English Wikipedia infobox (gallium, sulfur and bismuth via their Pearson symbols). AFLOW labels were checked against live AFLOW pages during the deep-research run.

---

## Sources

**Crystallography**
- Mehl, M. J. et al. *The AFLOW Library of Crystallographic Prototypes: Part 1.* Comput. Mater. Sci. 136 (2017). [arXiv:1607.02532](https://arxiv.org/pdf/1607.02532)
- AFLOW Encyclopedia of Crystallographic Prototypes: https://aflow.org/p/
- AFLOW prototype-label tutorial: https://aflowlib.duke.edu/prototype-encyclopedia/Tutorials/AFLOW_Prototype_Label
- Wikipedia: [Pearson symbol](https://en.wikipedia.org/wiki/Pearson_symbol), [Crystal family](https://en.wikipedia.org/wiki/Crystal_family), [Bravais lattice](https://en.wikipedia.org/wiki/Bravais_lattice), [Hexagonal crystal family](https://en.wikipedia.org/wiki/Hexagonal_crystal_family)
- Wikipedia mineral and element infoboxes: Kyanite, Azurite, Orthoclase, Gypsum, Topaz, Hemimorphite, Cassiterite, Rutile, Zircon, Calcite, Beryl, Pyrite, Almandine, Halite, Fluorite, and the gallium / sulfur / bismuth element templates
- Physics Today: [Polonium's simple cubic structure](https://physicstoday.aip.org/news/poloniums-simple-cubic-structure)
- WebElements, Polonium crystal structure: https://winter.group.shef.ac.uk/webelements/polonium/crystal_structure.html

**Photos and licensing**
- Wikimedia Commons, [Commons:Robert Lavinsky](https://commons.wikimedia.org/wiki/Commons:Robert_Lavinsky)
- The individual file pages linked in the gallery above

**Method:** I ran a multi-agent deep-research pass: 5 search angles, 21 sources fetched, 92 claims extracted and 25 verified with 3 adversarial voters each. None of the 25 verified claims was refuted. I then searched for the photos with the Wikimedia Commons API, read each file's licence from its metadata, and cross-checked the space groups against Wikipedia's infoboxes.
