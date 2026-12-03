# ShikaPlot

Two-dimensional diagrams of protein–nucleic acid interactions, in your browser.

**English** | [日本語](README.ja.md)

ShikaPlot draws schematic figures of how a protein contacts DNA or RNA: a ladder of the duplex with each contacting residue linked to the phosphate, sugar, base or groove it touches, and a view down the helix axis that shows at which angle each residue, helix or subunit sits. The figures are drafts for papers: every label can be dragged, and the SVG is split into named groups for Illustrator, Inkscape or PowerPoint.

ShikaPlot is a companion to the molecular viewer [ShikaMol](https://github.com/strb-sho7/shikamol), which does the structural analysis. A PDB ID or a structure file can also be given to ShikaPlot directly; ShikaMol then runs hidden inside the page for the analysis (with the same criteria).

**▶ Open: https://strb-sho7.github.io/shikaplot/**

---

## How to use

**In ShikaPlot alone**: under "From a structure…", enter a PDB ID or choose a structure file (.pdb / .cif, also .gz; dropping it on the page works too), pick the partner (nucleic acids or a ligand) and the distance, and press "Draw". "View in 3D (ShikaMol)" opens the same structure in ShikaMol in a new tab.

**Sent from ShikaMol**:

1. Open a structure in [ShikaMol](https://strb-sho7.github.io/shikamol/).
2. In the Analysis tab, under "2D interaction diagram (ShikaPlot)", choose the partner (the nucleic acids, or one ligand copy such as ATP A501) and the contact distance, and press "Draw in ShikaPlot". ShikaPlot opens in a new tab with the result, a new tab for each figure sent, so earlier ones stay open for comparison (a reload keeps the tab's figure; the browser keeps the last 30 figures sent). Protein–protein interfaces (between chains, or with a symmetry copy) are sent with "Draw in ShikaPlot" on each row of the "Chain interactions and interface area" table at the bottom.
3. Choose a layout, arrange the labels and save as SVG or PNG. "Save session" keeps everything as .json, to open again later (or drop it on the page).

The analysis is passed from ShikaMol to ShikaPlot inside the browser (both pages are on strb-sho7.github.io); neither structure files nor results are uploaded (a PDB ID is fetched from RCSB).

"Close session" closes the figure after asking. The interface language (日本語 / English) is switched at the right of the header and is shared with ShikaMol.

## Features

- Three layouts. The graph (vertical or horizontal) draws a base box with its sugar pentagon touching at the C1′ corner and the backbone running C3′ – phosphate – C5′ – C4′ (C5′ drawn by default, so the 5′ side bends as in a structural formula; it can also join C4′ directly), and a short stick (the glycosidic bond) between base and sugar (or touching); Watson–Crick pairs show two or three hydrogen bonds. RNA riboses carry a short 2′-OH stub, and contacts to the 2′-OH end on it. Nucleotide numbers go inside the sugar pentagons (default), inside the base boxes or outside the phosphates. Contacted nucleotides are filled in their strand colour (or each touched part in Okabe–Ito colours), and a touched major-groove edge gets a solid bar, a minor-groove edge three dots (distinct in greyscale too). Residue names stand in columns beside the strands (slanted 45° by default in the horizontal map, or on end or flat), coloured by chain, domain (typed as "name: chain ranges colour") or secondary structure. The ladder draws phosphate, sugar and base for each nucleotide. Marking which part is touched follows NUCPLOT (Luscombe et al. 1997) and DNAproDB (Sagendorf et al. 2017; Mitra et al. 2024)
- "Down the axis (angles)": viewed along the DNA helix axis (a cylinder fitted to the phosphates), residues and secondary-structure elements (α4, β2 …, numbered from each chain's N-terminus) sit at the angle around the axis of the mean of their atoms touching the DNA. The radius is either a ring for the part mostly touched (major groove, minor groove, backbone) or the distance from the axis (Å). 0° is the minor-groove side of the +1 base pair, at the top or the right, clockwise (seen from the 5′ end) or counterclockwise (from the 3′ end); the "Turn residues" slider turns the residues and names only, while the rings and ticks (0° at the top or right) stay; the note then gives where 0° points (e.g. minor-groove side of base pair +1 − 40°), and the ShikaMol 3D view can turn along. Each chain (or domain) can be marked by a line at its mean direction (the circular mean of the angles of its residues drawn, weighted by their contacts), by a sector for the range it covers (the narrowest angular range holding all its residues drawn), or not at all; the draft legend states the definition. Their name-and-angle labels are placed clear of symbols, residue names and tick numbers, and can be dragged. "Turn the ShikaMol 3D view to match" turns the 3D view the same way, so exported images can be laid over each other
- Base pairs are found in this order and coloured by kind: Watson–Crick (complementary bases, purine N1 – pyrimidine N3 ≤ 3.9 Å), Hoogsteen (purine N7 – pyrimidine N3 ≤ 3.5 Å), other (two or more base N/O pairs ≤ 3.4 Å). Unpaired bases keep their column and get a dashed outline. With several duplexes, one is drawn at a time
- Residues within the chosen distance (for other contacts; 4.0 Å by default. It is ShikaMol's contact criterion, one setting shared with every ShikaMol analysis, so changing it here changes it there) are placed next to what they touch. A line goes to the phosphate, sugar or base, with a colour and dash pattern for each interaction type (salt bridge, H-bond, water-mediated, other contact, …). The criteria are ShikaMol's. Hovering a line shows the atoms and distance (major or minor groove side for base atoms).
- "About this figure", a pane under the drawing (always shown; fold it to one line or drag its top edge to change the height): the structure and partner, the ShikaMol analysis the figure comes from (its number and title in the interface table, the interface area), the residues drawn (with typed interactions, with contacts only, metal ions) and those left out (hidden by hand or by display options), the number of lines and the criterion for each interaction type, and a draft figure legend and Methods text in English or Japanese with the references (PLIP, Shrake–Rupley), or a draft Results paragraph listing the interactions drawn (by major groove, minor groove and backbone for nucleic acids, by type for ligands and interfaces), to copy. "Copy all" copies the whole pane as text. The criteria are ShikaMol's: to change them, analyse again in ShikaMol ("Open in ShikaMol"). The pane is not part of the exported figure
- Full screen (⛶ at the top right of the drawing, or the F key; Esc or the button to return): only the figure, scaled to fill the screen, as in ShikaMol
- Secondary structure, in every kind of figure (Protein/Residues tab): the element (α2, β3, numbered from each chain's N-terminus) can be added after each residue name; in the two-column view the element bars are drawn on one straight line per column, and the name boxes of a column can share one width; the graph view also has the ○△□ symbols. The draft legend then says how the elements are numbered
- Numbering from the centre (−1, +1, with ′ for the other strand) or the residue numbers in the file. Labels in chain colours, with an optional chain tag and display names. Drag labels and legends (lines follow); dragged positions are kept in the browser, after a new analysis and when display options change
- Protein–ligand diagrams: the ligand's chemical structure with the residues around it. The ligand can be one residue or a group of residues bonded to each other (a glycan, or a compound split into several residues), and other ligands and ions nearby can be added to the same drawing (a metal with a nucleotide, a substrate with a cofactor); interactions between these parts (metal coordination etc.) are drawn too, and each residue of a group can carry a small name. The structure is drawn from the 3D atoms (projected on the plane that shows them best, then bond lengths, rings and angles evened out; no extra library), with the bond orders ShikaMol read from the Chemical Component Dictionary. It follows the usual conventions of chemical drawings (as in ChemDraw): hydrogens written on heteroatoms (OH, NH₂, or H₂N when the bonds come from the right), bonds stopping short of the letters, and double bonds placed by the usual rules (in a ring, the second line inside it; with a terminal atom such as C=O, both lines centred and running into the neighbouring bonds; otherwise a shorter second line on the side of the substituents). Each residue name is put on the side where its atoms really are; residues with typed interactions come closer than those with plain contacts. Contacts with a ring or charged group as a whole (π-stacking, cation–π, salt bridges) end at a dot at its centre. Residues can be drawn as name labels or as side-chain structures: each amino acid is projected the same way as the ligand (so it points as it does in the pocket) and lines start from the atoms in contact; the main chain is drawn only when it takes part (cut at N and C with short stubs, so it reads –NH and C(=O)–), in grey by default so the side chain in the chain colour stands out. Charged side chains are drawn as at neutral pH (Asp, Glu O⁻; Lys NH₃⁺; Arg NH₂⁺). Other molecules (nucleotides, other ligands, ions) stay as labels. Atoms, names and the ligand name can be dragged; the ligand can be turned in 30° steps or mirrored; atom names can be shown for contacted atoms or all; the bond width of the ligand and side chains can be chosen (interaction lines have their own widths). The SVG has the ligand's bonds, atoms and name as named groups
- Protein–protein interface diagrams (two facing columns): the residues of the two sides of an interface in a left and a right column, joined by lines in the style of each interaction type. Each column runs in sequence order, gathered by secondary-structure element (helix α, strand β, numbered from the chain's N-terminus), with a bar beside the names (rounded for a helix, an N→C arrow for a strand) and the element's name (α2, β9 …). The partner column can keep sequence order or reorder its elements to cut down crossing lines (each element stays in sequence order). Across a 2-fold axis with a symmetry copy each residue pair appears twice, turned round; it can be shown once (the default, with the lower-numbered residue in the left column). The symmetry operator (A1 = Chain A (-y+1,-x+1,-z+1/6) etc.) can be added as a note below the figure. Residue names, column headings, the note and the legend can be dragged (lines and bars follow); the SVG has the lines (by type), residues, elements and headings as named groups. Hover a line for its atoms and distance
- The side panel is dark as in ShikaMol (the drawing stays on white) and split into tabs: Figure, Interactions, Protein, and Nucleic acid (or Ligand); Figure, Interactions and Residues for a protein–protein figure. Drag the bar beside it to change its width (double-click for the default).
- Sizes: sliders for the phosphates, sugars and bases, the spacing per nucleotide and the overall width (base-pair length and distance to the residue columns), 50–200% of the default, in the graph and ladder views; in the axial view the plot size.
- Crowded complexes (CRISPR and the like): keep only residues with at least N typed interactions, or untick residues; the rest close up automatically, and residues moved by hand stay. "Auto-arrange" re-places the others for what is shown; "Reset the whole layout" (Figure tab) starts again from scratch. In the graph view the residue names stand in 1–3 staggered columns (automatic, or chosen), and each name has a white outline so lines passing under it do not hide it. Shift+drag (or "Move by chain") moves a residue with the others of its chain on the same side of the nucleic acid; the same chain on the other side is a separate group. Whatever the pointer is over and a drag would move (a name, an atom, a legend) is marked with a yellow box with a dashed edge; with Shift (or "Move by chain") every member of the group is marked, so you see what moves before you drag. The marks are not exported.
- Metal ions are drawn as element and charge (Mg²⁺, Na⁺, Zn²⁺ …) in the metal colour, and can be hidden. Protein residues coordinating a metal that touches the nucleic acid are drawn with a line to the metal (protein–metal–nucleic acid bridges, as in nuclease and polymerase active sites), in the ladder and graph views.
- Interaction lines can run over the nucleic acid (the default, so lines crossing it stay visible) or under it.
- Colour palettes as in ShikaMol (ShikaMol default, Okabe–Ito, pastel, grey) for the protein chains (or ShikaMol's own colours) and the DNA strands; single colours can still be picked.
- Sessions: "Save session" writes the analysis with the layout and settings as .json; "Open session" or dropping the file on the page continues from there.
- Save as SVG (editable in Illustrator, Inkscape or PowerPoint; the DNA, each interaction type, each chain's residues and the legends are named groups) or PNG (4×), or as JSON to continue later. Everything stays in the browser

## Planned

- Ligand diagrams: a choice of 2D layout from a chemistry library (e.g. RDKit.js) for ligands whose projection is crowded.
- Atom-level detail of base and side-chain recognition (chemical structures of bases and side chains).
- Single-stranded and multi-strand nucleic acids (hairpins, R-loops, CRISPR complexes, transcription bubbles).

## Your data

Everything runs in your browser. Structures and results are never sent anywhere, so unpublished structures are safe to use. Label positions are stored only in your own browser.

## References

The idea of marking which part of a nucleotide a residue touches follows:

- Luscombe NM, Laskowski RA, Thornton JM (1997) NUCPLOT: a program to generate schematic diagrams of protein–nucleic acid interactions. *Nucleic Acids Res* 25:4940–4945.
- Sagendorf JM, Berman HM, Rohs R (2017) DNAproDB: an interactive tool for structural analysis of DNA–protein complexes. *Nucleic Acids Res* 45:W89–W97. doi:10.1093/nar/gkx272
- Mitra R, Cohen AS, Sagendorf JM, Berman HM, Rohs R (2024) DNAproDB: an updated database for the automated and interactive analysis of protein–DNA complexes. *Nucleic Acids Res*. doi:10.1093/nar/gkae970

Colours for nucleotide parts use the Okabe–Ito palette.

## Author and contact

Sho Ito (Nara Institute of Science and Technology)

Please send bug reports, requests and questions through "[Issues](https://github.com/strb-sho7/shikaplot/issues)" in this repository.
