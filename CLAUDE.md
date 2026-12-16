# ShikaPlot — notes for Claude

ShikaPlot draws 2D diagrams of protein–nucleic acid interactions (and, later, protein–ligand ones) in the browser.
It is the drawing companion of ShikaMol (https://github.com/strb-sho7/shikamol), which runs the analysis.
It is published with GitHub Pages at https://strb-sho7.github.io/shikaplot/ from `main`.

## The owner and how we work

- **Reply in Japanese**, plainly, and say what was and was not checked.
- The owner is a structural biologist (X-ray, cryo-EM; DNA repair proteins). The figures are drafts for papers
  that the owner finishes by hand, so editability (named SVG groups, draggable labels) matters as much as looks.
- Each change follows this flow:
  1. Implement the change and test it in a browser (Playwright, see below).
  2. Report in Japanese, with screenshots when the change is visible.
  3. **Do not push until the owner says 「送って」/「おくって」.** Then push a feature branch made from
     the latest `origin/main` (one topic per branch) and open a PR with `gh api repos/strb-sho7/shikaplot/pulls`.
- The owner merges PRs themselves. Never push to `main`, force-push, or merge.
- When citing papers or software, check the reference (WebSearch) and give the source.
- Do not copy the look of other tools (DNAproDB, LigPlot+, …): ideas may be borrowed and credited, the drawing is
  ShikaPlot's own.
- Keep the token cost down: never read `index.html` whole; grep for a name, then read only that part.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app: HTML, CSS and one `<script>`. |
| `README.md`, `README.ja.md` | Feature list (English, Japanese). **Update both** when a feature is added or changed. |
| `manifest.webmanifest`, icons | PWA files; the icon is ShikaMol's deer above a DNA ladder, on white so it is told apart from ShikaMol's dark one (the favicon is an inline SVG in `index.html`). |

## How data arrive

- ShikaMol's chain–chain section (Analysis tab) lets the owner pick the sides; a row whose one side is nucleic acids only or
  ligands only is a 2D-map row (the old "2D interaction diagram" section is hidden there, still used by the embed). `dnaMapData()` (nucleic
  acids) or `ligMapData()` (one ligand copy) in its `index.html` analyses the active structure and writes the result to
  localStorage `shikamol_dnamap:<id>` (newest 30 kept; `shikamol_dnamap_last` names the last), then opens a new tab
  `../shikaplot/?d=<id>`. Both pages are on strb-sho7.github.io, so they share localStorage. Each tab keeps its own figure
  (`mapId`, `setMapId`, `boot`); figures made here from a structure or opened from a session are stored the same way
  (`mapStore`). Without `?d` the last one opens; the old single key `shikamol_dnamap` is still read.
- A saved JSON (`{shikamolDnaMap: 1, data, layout}`) can be opened with "Open".
- "構造から作る…" (`#srcBox`, `srcLoad`): a PDB ID or structure file goes to a hidden ShikaMol frame (`../shikamol/?embed=shikaplot`,
  `shikamol()`, `ask()` with postMessage `sp: load | with | analyze`), which reuses or adds an interface-table row there and returns the data. `D.ana` (row number, title, cut, areas) names
  that ShikaMol analysis; `anaNote()` shows it in the panel footer. `#srcCut` is ShikaMol's shared contact criterion (localStorage `pdv_crit2`, key `cont`, default 4.0 Å, 3–6).
  "3D を ShikaMol で見る" opens ShikaMol in a tab (`?pdb=` or the file handed over at `#shikaplot-open-structure`).
- Data (`v: 2`): `nts` (nucleotides: chain, number, base, `hasP`, `p3`, coordinates `xp` (P), `xc1` (C1′) and `xb` (centre of the base rings, missing for an abasic site and in older data)),
  `pairs` (`[i, j, 'wc'|'hg'|'other']`), `res` (residues with `ss` and `sse`, e.g. `H4`), `contacts`
  (residue key, nucleotide index, `part` P/P3/S/O2/B, groove `g` M/m, type `t`, distance, atom names, residue-side
  atom coordinates `xr`), `colors`, `crit`, `cut`. Metal ions in `res` carry `ion` (element); `mlinks`
  ({m: metal key, r: protein residue key, d, ra, ma}) are the protein residues coordinating them (`bridges`, `withBridges`,
  `bridgeLine`; ions are drawn by `resText`/`labCol`, options `ions`, `mBridge`; in the unrolled maps as a ball with the element, `ionBall(r)` (`S.opt.ionBall`, default on, `#oIonBall`), `ionR()` (size slider `sz.I`), `ionDraw`: `labelSize` and `dpExt` give the ball's size so the layouts treat it as a name).
- Ligand data (`kind: 'lig'`): `lig` ({rn, ch, rs, ic, desc}), `atoms` ({n, el, x}), `bonds` (`[i, j, order]`, orders
  from the CCD as ShikaMol read them), `res`, `contacts` with `la` (ligand atom indices: one atom, or a ring or charged
  group) instead of `n`/`part`. With several residues (a bonded group, or ligands and ions added to draw with it)
  `lig.parts` lists them ({rn, ch, rs, ic, tag, c = which part}), each atom carries `r` (its residue tag) and `c`, and
  `inner` holds the interactions between the parts (`la`, `lb`). Atom keys are then `a:<tag>:<name>`. Amino acids in `res` carry `atoms` and `bonds` for the side-chain drawing
  (older ligand files lack them; the switch is then disabled). Its layout is kept under `shikamol_dnamap_layout:<name>|lig|<ch>|<rn><rs><ic>` (parts joined by `+`).
- Nucleic-acid data as two columns: `#oKind` has 'pp' (`kindSel`); `ppSwitch` keeps `S.opt.asPP` in the nucleic-acid layout, `start`
  then converts with `naToPP` (data `kind: 'pp'` with `na` = the original, layout under the pp key, shared with ShikaMol's own pp
  row of the same sides); choosing V/H/axis goes back. Nucleic `res`/`nts` may carry `bsa`/`sasa` (newer ShikaMol).
- Protein–protein data (`kind: 'pp'`), sent from a row of ShikaMol's interface table (`ppMapData`): `pp` ({chA, chB, sym,
  sym2}: the two sides as ShikaMol names them, plus `chains` (newer data: per protein chain {ch, seg: modelled stretches, sse: [name, from, to]}), `*` for "everything else", the symmetry note and whether it is a 2-fold
  interface), `res` with `side` (0/1), `ss`/`sse`, `bsa`, `sasa`, and `contacts` with `a`, `b` (residue keys of the two
  sides) instead of `r`/`n`, plus `aa`/`ba` (atom names), `w` and `twin` (the turned-round copy of a 2-fold pair). Its
  layout is kept under `shikamol_dnamap_layout:<name>|pp|<chA>|<chB>`.
- Changing the data format means changing ShikaMol too; keep old JSON files readable.
- The axial view asks ShikaMol to turn its 3D view by writing localStorage `shikamol_dnamap_view`
  ({center, dir, up}); ShikaMol listens for it.

## Map of index.html

- Names of the three parts of the screen in user-facing text and both READMEs (the owner chose them, the same as in
  ShikaMol): 操作パネル / control panel (left, `#side`), 図表示画面 / figure window (top right, `#wrap`; ShikaMol's is
  分子表示画面 / molecule window), 結果パネル / results panel (bottom right, `#info`, headed この図について).
Sections start with `/* ----------` banners: `grep -n "^/\* ----------" index.html`.

- State: `D` (data), `S` (layout and options, saved per structure name in localStorage
  `shikamol_dnamap_layout:<name>`), `G` (derived ladder). `S.opt.kind` is the layout: `dpV`, `dpH` (graph),
  `axis` (down the axis), `ladder`, `ladderV`. In the UI these used to be four entries (縦・文字 `dpV`, 縦・枠 `ladderV`, 横・文字 `dpH`, 横・枠 `ladder`)
  (`setKind`; `vert()` covers dpV and ladderV, `isLad()` the two boxed-name ones; the panel shows only 縦 / 横 / 軸方向 (`#oKind` V | H | axis,
  `kindDir`) and the name style `#oNameSty` text | box | fill (in the Protein tab after the residue-name switch, followed by the name angle `#oRot`, the turned-arm choice `#oNameTurn` and the gap slider) (`nameSty`, `unrolledKind`): text is dpV/dpH, box and fill are ladderV/ladder
  with `S.opt.style` (fill = box without outline, `boxed()`; the first row stands `NAME_GAP` from the phosphates, each name lined up on its edge nearest the strands (`dOf` in `autoPlace`), and `spreadNames` moves
  names laid out now up to `SPREAD_MAX` apart where there is room; name angles: `nRot()` (flat | diag | up, `S.opt.nameRot` shared by all
  styles, else text keeps `rot` and boxes are flat; flat in the vertical map), `S.opt.nameTurn` page (default) | arm: names on turned
  arms stay level (text laid out as in the other map where the arm is about a quarter turn: `pageVert`, `outNeg`, `dpExt(r, eV)`) or turn
  with the arm (boxes: `labAng`, drawn with rotate, clipped by `lineEnds(…, ang)`, kept apart in their own frame by `labGap`/`labClear`;
  `labBox`/`labSize` give page bounds); the split choice `#oMulti` (らせんの分け方: 分けない | らせんごと) is a select one | multi (buttons); before that `untangle` tries places within about a
  nucleotide for each new name and keeps the one whose lines pass through fewest names and run along fewest other lines (`segHitsBox`,
  `segAlong`); both are skipped while `layoutScore` runs (`scoring`)); `autoPlace` works in (u, v) through `UV`/`XY`). Positions are kept per layout (`S.posK`); switching the name style between text and boxes (`restyle`) carries the figure over: each name's centre is read on its arm's straight helix (`keepArms`, `armLocal`), scaled by the column width, put back with `bendArm` by `carryApply` (called in `drawDp`/`drawLadder` before names are laid out; then `unclash`), and the hand edits, `movedK` and the `layoutPick` choice (`carry.pick`) replace the other layout's; legends are laid out anew unless moved by hand; labels the user dragged are kept
  when options change (`S.movedK`, `relayout()`). Changing what boxed names say (`oSseTag`, `oTag`, `oFmt`) goes through `keepNames`: names keep their centres and `carryApply` (`carry.same`) only runs `unclash`; text names and other views lay out again (sseTag) or redraw as before.
- View turned round (unrolled views; `S.opt.view.V|H = {b, a}`, `#oViewB` / `#oViewA`, `turnView`): `viewFlip()` is applied at the last step
  to the page in `XY0` (b: u → 2·`flipMid()` − u, seen from the back; a: v → −v, turned over about the axis) and undone in `pageUV` (`UV` goes through it),
  so layouts, bends, helix placements and hand edits turn with it; texts are not mirrored. Page-side shortcuts read it: `outNeg`, the arm-mode `side` in `drawDp`,
  the groove marks in `drawNA` (kept on the legend's side, `gs`), strand-end labels (the direction-based branch), ladder legends (under the bbox), `drag.vis` (`flipDet`).
- `buildLadder` — duplexes (chains joined by ≥ 2 pairs), columns, partners; several strands on one side are ordered by their
  partners' positions, a strand with missing nucleotides piece by piece (`pcs`: a transcription bubble's non-template strand around the RNA). In `drawNA`, a strand end with another strand of its row within two columns (nick, short gap) gets a small
  draggable label beyond the phosphates (`g.nick`, `S.pos['__end:<ch>:<5|3>']`). Bends: `dnaBends()` (cached in `G.bends`: arms
  split where the strand pair changes, axis = smallest eigenvector of the C1′–C1′ scatter, `BEND_MIN_BP`), `bendAt`; used by the
  info pane, `draftText` and `resultsText`. `fitAxis` is the cylinder fit shared with `helixFrame`.
- Bent drawing (`S.opt.bend`, `S.opt.bendMode` struct | right | step, `S.opt.bendAng`; select `#oBend`; unrolled views, `isDp()` and `isLad()`):
  `bendPlan()` → `G.bendPlan` (one entry per bend ≥ 20°: `up` along the helix, pivot `vp` on the inner edge, `phi`, and for step
  a shift `tu`/`tv`; `bendStep`, `bendArm`, `armAt`; `drawNA` draws strands crossing a shifted bend as steps). Changing it
  lays out the other unrolled layouts again (`relayoutUnrolled`); `draftText` says how the bend is drawn.
  Handles (`bendHandles`, class `ui`, key `__bend:<i>`; left out of exports with `.hl`): dragging turns the arm (`phi`)
  or, side by side, moves it (`tu`/`tv`), kept per layout in `S.bendAdj[kind][i]` (`bendAdjOf`, read by `bendPlan`);
  during the drag everything keeps its (u, v) and arm (`armLocal`, `bendArm`); at the end of a bend, helix or line drag names stay where that put them and only overlapping ones move apart (`endDrag` sets `carry = {same: true}`, `carryApply` → `unclash`; laying them all out again sent names of helices that did not move far out); pressing a handle
  (`handPick`, `handSel`, marked `.hsel`) shows the put-back button `#ntBtn` (`backWhat`, `backUi`, `backRun` → `bendResetArm`; no reset by two presses).
  `bendReset` now only times the two presses that pick a nucleotide. Changing the bend option clears `S.bendAdj`. `XY` = `XY0` ∘ `bendUV` (arms beyond a bend turned
  about its pivot), `UV` = `unbendUV`; shapes of one nucleotide (sugar, base box, C5′/C3′ corners) go through `XYk(u, v, armAt(u))`
  so a bend at their column does not tear them between two arms; `turnAt` gives the page rotation for upright-drawn rects. `autoPlace` then works per
  arm (`arm`, `mix`: spacing of upright names on a turned arm), keeps names on their side of the corner's halving line
  (`corner`), places names near the inside of a bend on the page (`clear`: other names and nucleotide points), and
  `unclash` settles them. Legends go under `root.getBBox()`.
  `unbendUV` gives a point in reach of two arms to the one whose ends it is furthest from; places along the helix are
  read on the straight helix (`unbent(f)`). Graph views: `autoPlaceDp` limits each name to its arm (`cornerLim`: inside
  a bend, its side of the halving line; `pack1D` takes `lo`/`hi`), and `drawDp` turns names with their arm (`turnAt`),
  flipped by 180° where they would read upside down.
- Flipped-out bases: `flipFound()` (cached on D as `__flip`, n → Å; unpaired, Watson–Crick pairs on both sides within 5 nt, base centre `xb` ≥ `FLIP_MIN` (10 Å) from the axis of the C1′ midpoints of those pairs (`mainAxes`), or C1′ ≥ `FLIP_C1` (11 Å) when there is no base; nothing for data without `xb`), `flipShown(n)` (`S.opt.flipOut`, `#oFlip`; not loop or linker nucleotides): `ntUV` mirrors the nucleotide across its phosphate line; names get the room beyond it only near it: `flipRoom(side, u, half, n, step)` (on that side within 1.5 columns, rows not already beyond `flipReach()`) is added in `autoPlaceDp` (from `dpBase0()`) and in `autoPlace`'s `dOf`; `dpBase()` (= `dpBase0()` + the room when `flipAny()`) is kept for `placeMissing` and the centre line; the nucleotide title and `draftText` give the distance.
- Junction detection in `buildLadder`: `NA_DLOOP` = true for a D-loop, 'ring' for strands paired round in a ring (four-way junction); either makes the split default to by helix (`oMulti` is offered only when `G.nHel` > 1).
- Several helices (`G.segs`; `S.opt.multi`, default on only when `buildLadder` finds a strand paired with itself or an odd
  ring of strands, `G.clash`; box `#oMulti` shown when `G.nHel` > 1): `buildHelices` (helices grown from stacked pairs, `step`
  across ≤ `SEG_LOOSE` unpaired and across a nick; hairpin loops and single-stranded runs into `lt`/`lb`/`rt`/`rb` of a helix (a run stops where residue numbers jump; such a join is kept in `segLinks` with `gap: true`, not used for stacking, and `drawNA` draws it dashed (`backbone-gap-<ch>`), on one ladder just outside the phosphates);
  segments sorted longest first, columns made by `ladderCols` and joined with `SEG_GAP` empty columns `{t: -1, b: -1}`).
  Each segment is an arm: `segBase` (structure projection with `mainAxes`, overlap pushed apart, `S.opt.segDir` tidy (default) |
  struct | flat; changing it rebuilds G, since with tidy (`segTidy`) each linker nucleotide between two helices is a one-column
  segment with `link: true`; a run of ≥ `SS_BAND` (6) nt between two helices is instead one `kind: 'ss'` segment with `band: true`,
  placed, stacked and handled like a helix, unless `S.opt.ssBand === false` (`#oSsBand`, rebuilds G; draft text names the bands)). Tidy: `segLinks` (joins x → run → y between segments, `G.segOf`), `linkEnds`, `tidyPlace`
  (stacks of helices joined across ≤ 1 nt, then rows (`lanes`) on the structure's side or, with `S.opt.segSide` strand, the side the strand leaves from, flip and shift by cost;
  room from the names), `segRoutes` (right-angle lines kept off helix boxes, linker nucleotides placed on them, corners in
  `G.legs` keyed `x>y`, drawn by `drawNA`; linker segments have no handles and their names in `drawDp` are not turned). Then
  `segPlace` (+ `S.segAdj[kind][k]` {dx, dy, th}; a placement may carry `m: -1`, the helix drawn as its mirror image: only for a D-loop, `NA_DLOOP` set in `buildLadder` when a strand's pairs with one partner lie inside those with another; it also makes the split and `segSideOf()` default to by helix / strand; `tidyPlace` then tries ways 0–7, mirror = bit 4, and bend entries carry `mr: -1`, read by `bendStep`, `armLocal`, `unbendUV`), `segPlan` turns absolute placements into bend entries with `seg: true` (used
  by `bendPlan`; `unbendUV` then picks the nearest helix axis; corners, steps and bend text skip them). Handles `segHandles`
  (`__seg:<k>:m|r|f`; the first helix gets ✥ only; `f` is the ⇄ button, `segMirror(k)`: `segAdj[kind][k].m = -1` multiplies the placement's
  own `m` in `segPlace`, kept by `segResetArm`, part of `layoutPick`'s hash; on the first helix `frame0`/`frOut`/`frIn` carry the mirror; drawn as two arrows turned by `armTurn`), `segResetArm`, `#bSegReset`. The first helix is the frame the others are placed in; its own placement `G.segP[0]` (turned by its ↻, `segAdj[kind][0].th`) places that frame on the page through `frame0`/`frOut`/`frIn` in `bendUV`, `bendArm`, `unbendUV` and `armLocal` (identity unless turned), so it turns alone and the joining lines, made from the placements, stay in step;
  dragging it (`segMoveFirst`, placements kept in `G.segP`) moves the others the opposite way and shifts the drawing back on
  the page while dragging (`drag.vis`, undone for the point `holdAt` keeps); its ✥ pressed, the put-back button resets every helix. `segMain` places a residue by the helix it touches most; `autoPlaceDp`
  packs names helix by helix; with tidy, `dpUnclash` then moves overlapping names apart (`unclash` with `nameBox`, the page box of a
  graph-view name as `drawDp` draws it). Clearest layout (`S.opt.segOpt`, default on): `layoutPick` tries each stack's four ways
  (`tidyPlace(st, force)`, ways in `G.tidyCh`, local costs in `G.tidyCost`, only those within `SEG_SLACK`·W of the cheapest),
  a stack at a time, scored by `layoutScore` (names placed on a copy of `S.pos`; overlaps and crossings, `segX`, `segBox`, `boxX`;
  parts in `G.scoreParts`); kept in `S.segPick[kind]` with a hash of what it depends on, `relayout()` when it is chosen anew.
  Linker names (`S.opt.linkOut`: 'out' (default; old `true`) | 'contact' | `false`): `outsideNames` (called by `dpUnclash` and before `autoPlace`'s `unclash`) puts
  names whose main nucleotide is in a linker of ≥ `OUT_MIN` nt in rows on the free side (`G.segBoxes`) of the leg holding most of
  its nucleotides (with 'contact', names whose contacts stand out on the other side go there while it has room before a
  helix beside the line, `sides[].room`); `layoutScore` counts a linker nucleotide by what is drawn of it (`ntBox`).
  `segRoutes` keeps the lines in `G.routes` and avoids crossing earlier ones; two ends within `STRAIGHT_MAX` (10) columns whose right-angled line is fiddly (a leg under 0.8 W, or three corners or more) are joined straight (`near`: not reshaped by hand, ≤ 1 linker nucleotide, crossing no other line, and no point along it inside a helix as drawn, `inHelix` (own helices shrunk a little); no leg handles, `rep` null). Lines reshaped by hand: `S.routeAdj[kind]['x>y']`
  {o, q (legs: the first along `o` u|v, then alternating, q[i] = each leg's coordinate across), t (fractions of the way for the
  linker nucleotides)}; `routeRep` (line → legs), `routeLegs` (legs → points, short steps to the ends), `routeClean`;
  `G.routeInfo` feeds the handles (`__leg:<x>y>:<i>`, `__lnt:<x>y>:<k>`, drawn in `segHandles`, dragged like `__seg`).
  Cleared with the helix layout options, `#bSegReset`, or when `layoutPick` turns the helices another way. Strand ends in `drawNA` have their own branch. `ntNumber` uses residue numbers.
- Ladder view: `drawLadder`, `autoPlace`, `ntPoint` (= `dpPoint`). Its nucleotides are the horizontal graph view's: `dpSizes` and
  `drawNA` are shared; layouts saved before this (no `S.opt.ladV`) lose their ladder positions.
- Graph view: `drawDp`, `dpPoint`, `sugarCorner`, `o2Point`, `autoPlaceDp` (columns with `pack1D`), `dpLegend`,
  domains (`parseDomains`, `domainOf`).
- Axial view: `helixFrame` (cylinder fit to P atoms with `nelderMead`; 0° = minor-groove side of the +1 pair),
  `drawAxis`, `axLegend`. Chain marks: `subStyle()` (`S.opt.subStyle` line | fan | none; old `subArrows`), `G.subAngles`; their labels (`subLabs`, keys `__sub:<c|d>:<name>`) are placed after the residue names, clear of `boxes`, and keep a dragged place (`movedOf`); angle text through `fa()` (`S.opt.axFmt` 360 | pm); `spinTo` turns dragged names only and lays the rest out again;
  the draft legend (`subTxt` in `draftText`) states how they are computed, so keep the two in step. The "残基を回す" slider (`axSpin`, `spinTo`) turns the residues only; rings and ticks stay (`zB`), angles
  are read from the ticks (`shown()`), and `axOff()` (= `ang0` − sign × spin) gives where 0° points for the note and legend.
- Ligand view (`S.opt.kind = 'lig'`, `isLig()`): `ligProj` (projection on the main plane, `mainAxes`), `ligLayout`
  (relaxation: bonds, regular rings, 120°), `ligRingsOf`, `ligFrame` (projection → drawing, for 3D directions),
  `placeIons` (called by `ligLayout` after `relax2D`: each atom with no bond goes beside the atoms within `ION_REACH` (3.0 Å) of it in 3D, about one bond from their centre, clear of atoms, bonds and ions placed before it; tried on rings of points, ions with most partners first), `autoPlaceLig` (names keep 22 from an atom with no bond, 12 from the others; at the end `hitBox` sends a name still on an atom's letters, a bond or another name to the nearest free place; the title `__lig` is an obstacle only once moved by hand), `drawLig` (atoms with no bond, metal ions, go in `#ligand-ions` on a white disc, added to `root` last so they stay above the lines; `ligTitle` puts the title under the atoms and names unless moved by hand), `ligTransform` (turn/mirror). Shared with side chains (`S.opt.resDraw = 'struct'`):
  `ringsOfGraph`, `relax2D` (an atom with four bonds is a cross: opposite pairs 180°, the two neighbours that lead on (a phosphate's chain) opposite; `crossFix` sets the terminal atoms onto the cross a third of the way through, since from the projection they are often caught on the wrong side; a ring atom with two bonds out of the ring (`exo`) is not a cross: the two outer bonds share the room outside the ring at even angles, and `crossFix` sets terminal ones there), `chemLayout` (H counts, charges, label gaps), `drawLabels`, `drawBonds`
  (double-bond placement); side chains in `sideChain` (cached in `G.frag`), `fragPoint`, `drawFrag`. Atom positions are `S.pos['a:<atom name>']`. The switch `#oResDraw` (names | structures) is in the Protein tab, in the ligand view only.
- Protein–protein view (`S.opt.kind = 'pp'`, `isPP()`; `S.opt.ppDir` v | h, `ppH()`: two rows, `ppY`, positions of the other direction in `S.posK['pp:v'|'pp:h']`; a side may be several chains, 'A+B', worded by `ppSide`, `ppMulti`; labels with a space or ★ are ranges or selections, `ppIsCh`; `ppUnstack` moves covering names apart, the last dropped (`ppLast`) and hand-moved ones first): `ppShown` (filters; with `ppFold` keeps one copy of each
  2-fold pair, lower-numbered residue on the left), `ppColumns` (blocks per chain and element; `ppOrder: 'cross'` orders the
  partner's blocks by the mean row of their partners), `autoPlacePP`, `drawPP` (lines cut at both labels, element bars
  from the current label positions, headings `__pp0`/`__pp1`, symmetry note `__ppSym`). Circle (`ppDir` 'c', `drawPPCircle`, called from `drawPP`): names along the radius (`cDeg`; the transform keeps ` rotate(…)` through drags), chords as quadratic curves, element ring and chain ring (`ppRing`, names `__ppc:<ch>`); `S.opt.ppCirc` res (even spacing, side B turned round up the left) | seq (`ppCircChains`: `D.chains` {ch, seg, sse} from newer ShikaMol, else the residues' range; names spread by `pack1D` with leaders from the axis `Rc`; ticks `ppTicks`); positions in `S.posK['pp:c' | 'pp:cs']`.
  Residue numbers shown can be shifted per chain: `S.numOff` {ch: n} (`numOff`, `rsShow` in `resText`, `anyOff`; field `data-cho` in the chain rows; the draft legend states it; `domainOf` reads domain ranges in these numbers). Keys, hover titles and data keep the file's numbers; ligands and ions are not shifted. `cRes(c)` gives a contact's residue
  keys in every view.
- Panel buttons: `segify(side)` (end of `panel()`) turns each select with 2–6 short entries into a `.seg` row of buttons
  that sets the hidden select and sends `change` (so handlers stay as they were); `SEG_SHORT()` gives short texts per select
  id and value (the full entry becomes the title); the line-style selects (`data-ty`) stay lists. The nucleic-acid layout
  (`naLay`: duplex, several helices, helix options, top strand) is in the Figure tab. The bend choice offers straight /
  struct / step; 'right' and the typed angle (`bendAng`) still work for old layouts and are shown only when set. The
  angle being set is drawn beside the pointer during a bend drag (`drag.at`, class `ui`).
- Panel: tabs `fig`, `ix`, `prot`, `nuc`/`lig` (`ptab`, kept in localStorage `shikaplot_tab`); width bar `#sbar`
  (`shikaplot_sideW`). Options added: `sz` (graph-view size factors P, S, B, W, A, and N: the gap to the names alone, `DP.gap` and `autoPlace`'s `NAME_GAP`, its slider in the Protein tab under the name style; `nameClr()` (8 × N, at least 2) is the clearance from nucleotides in `autoPlace`'s `clear`, `untangle`, `spreadNames` and `unclash`; applied to `DP` in `drawDp`),
  `linesTop` (interaction lines moved over the nucleic acid in `draw()`), `palP` / `palN` (palettes `PALS`, as in ShikaMol),
  `lanes` (graph-view name columns, 0 = auto), `minIx` (filter in `shownContacts`). Ladder sizes come from `ladderSizes()` (DP sizes, wider columns).
  `dragChain` / Shift: `dragGroup` (same chain, same side by `sideOf`) moves together. Hovering marks what a drag
  would move (`hov`, `hlShow`: `.hl` rects inside the dragged groups, removed in `svgText()`).
  Type `att` (静電的引力（水素結合なし）) exists only here: with `D.crit.merge`, `splitSalt` (in `start`) turns `salt` contacts without `sub` into `att` and names `salt` 塩橋（水素結合あり）; `saveData` turns them back for files and `mapStore`, so the data format is unchanged. Distances on lines: `S.opt.dist` (`#oDist`), `distLabel` (not for `DIST_SKIP` hyd, cont), used by `contactLine`, `drawLig` and `drawPP`.
  Type `cho` is ShikaMol's weak C–H···O hydrogen bond (thin dotted, `D.crit.cho` = the H···O limit; Derewenda 1995 in the references); `namedCont` also drops types this version does not know. Only named interactions are drawn: `start` drops `cont` contacts unless ShikaMol named them CH–π or S–π (`namedCont`; close contacts of no type,
  which ShikaMol still sends and older files hold), so type `cont` is now "CH–π・S–π" (on at first; `types.cont.on` also decides residues with
  only them; a layout saved before, without `opt.contNamed`, gets it on once in `freshLayout`). `palN` defaults to 'mol'. Zoom and move: `zoomAt`,
  `panBy` (pinch through pointer events on `#map` in capture, `gesturechange` in Safari, the wheel on `#wrap`: a mouse wheel zooms, a trackpad swipe moves (`fromPad`: wheelDeltaY = −3 × deltaY, deltaX, `padUntil`), Ctrl/⌘ + wheel
  (pinch) zooms, Shift + wheel moves sideways; moving is also the right or middle mouse button anywhere on the view, Space + left drag (`spaceHeld`,
  `#wrap.hand`), or one finger on the white room); `centreFig` (`#midBtn` ◎ 中央へ, C key) puts the figure back in the middle; in full
  screen they change `figView` (applied in `fit()`), otherwise `S.opt.zoom` and the scroll of `#wrap`.
  Outside full screen `fit()` puts a margin of half the view round `#map` (kept in step by a ResizeObserver on `#wrap`) and
  centres the scroll when the figure or layout changes (`fit.key` = mapId|kind); panning is taken on `#wrap` in capture (the figure and the
  white room, not overlays or scrollbars); `svgText()` drops the margin style.
  Dragging: moves and drops are taken on `window` (a handle drawn anew loses its pointer capture); `#map` has
  `overflow: visible` so what leaves the frame during a drag stays visible; `endDrag` refits through `holdAt` (the point
  under the pointer stays put: scroll, or `figView` in full screen). Arm and helix drags keep names with `keepArms()`
  (a residue goes with the arm of the nucleotides it touches, strand-end labels with their end, legends stay).
  Round hairpin loops (`S.opt.loopRound`, default on, `#oLoopRound`): `loopPlan()` (run at the end of `dpSizes`) puts each loop nucleotide
  (`h.rt` + `h.rb` of a helix with `h.loop`) on a circle through the closing pair's sugars, as `G.loopT[n]` {u0, x, y, c, s} (move and turn of
  the whole nucleotide about its column on the axis), applied by `ntUV` before the hand shift; `g.loopU`/`g.loopV` (reach of the loop) feed
  the ↻ handle and the boxes in `segRoutes`.
  Nucleotides moved by hand one at a time: two quick presses on a nucleotide (`data-ntpick`, `ntPick(n)`) pick it (`ntSel`, framed; a press on the empty room or Esc ends it; `#ntBtn` in `#figTools`, shown meanwhile, puts it back):
  `S.ntAdj[kind][ch:rs+ic] = [du, dv, turn]` in the frame of the nucleotide's arm (`ntArm`; turn in radians about the sugar,
  only for unpaired nucleotides, at most `NT_TURN` = 90°, through the ↻ handle `__ntr:<n>` shown for `ntSel`), applied by `NX`/`NXk`
  to every part drawn in `drawNA` and to `dpPoint`, `sugarCorner`, `c5Path`, `o2Point`, `pentaUV(…, n)` (so lines follow); each nucleotide
  `<g>` has `data-drag="__nt:<n>"` (only the picked one; drag: `drag.nt` without `drag.route`; Shift = across only; names are not laid out
  again).
  Hand edits per look: `switchLook(change)` keeps `HAND` (pos, posK, movedK, bendAdj, segAdj, routeAdj, ntAdj, segPick, and plus1) in
  `S.looks[lookKey()]` (multi, ssBand, segDir, segSide, segOpt, dup, top, bend, bendMode, bendAng, unset ones as their defaults) before
  oMulti / oSsBand / oSegDir / oSegSide / oSegOpt / oDup / oTop / oBend / oBendAng change, and brings back those of the new look; a new
  look starts as before (cleared). `#bResetAll` (初期状態に戻す) clears all of it, every layout and look.
  Undo: `UNDO` (past/future/cur JSON snapshots of `S`), `undoCheck` after each pointerup and change, `undoGo` (Ctrl/⌘+Z, Ctrl+Shift+Z / Ctrl+Y;
  rebuilds G with `buildLadder`), `undoReset` in `start()`; the buttons `#undoBtn` / `#redoBtn` in `#figTools` (`undoUi`).
  Every strand-end label in `drawNA` is draggable (`endLab`, key `__end:<ch>:<5|3>`; follows the strand until moved).
  `placeMissing(cs)` after the automatic placement (both unrolled views and `layoutScore`) puts any name left without a place beside
  what it touches, so one missing name never stops `draw()` (it did when `autoPlaceDp` left out names whose nucleotides lay beyond every
  helix's columns; such names now go with the nearest helix, `it.grp`).
  Hiding residues calls `relayout()`; the header's "自動調整" keeps residues moved by hand, `#bResetAll` does not.
- Info pane under the drawing (`#info`, `infoUpdate()` called at the end of `draw()`): `infoCounts` (residues drawn / left out, lines per
  type, in the same terms as the views), `critOf(t, en, full)` (criteria from `D.crit`; `full` adds the angle and offset conditions, used by the detailed Methods draft; ShikaMol sends hb, salt, merge, sExtra, hyd, pi, catpi, metal,
  hal, and acc: the acceptor-side angle of hydrogen bonds), `subL` / `subNote` (ShikaMol's bracketed note `sub` of a contact, e.g. CH–π: shown in line titles only, and the pane says the figure does not draw them apart), `draftText(en)` (draft legend, Methods, references), `resultsText(en)` (draft Results paragraph; both take `short`, from `infoLen` / `#iLen` / `shikaplot_infoLen`; `#iDoc` switches, `shikaplot_infoDoc`), `infoText` ("Copy all"). Height `shikaplot_infoH` (bar `#ibar`), folded
  `shikaplot_infoShut`, draft language `shikaplot_infoLang`. Full screen: `setFigOnly` (body class `figonly`, `#fullBtn`, F / Esc).
- Secondary structure: `sseName`, `tags(t, r, f)` / `tagW` add the chain tag and, with `S.opt.sseTag`, the element after
  every residue name (all views; the axial view puts it in `sub`). Two-column view: `G.ppW` (even box widths, `ppEven`) and
  one bar line per column (`ppSse`).
- Chains listed for the reader (legends, the chain rows, texts) are sorted by `chainCmp` (A … Z, a … z, AA, numbers after letters), the same order as ShikaMol's and ShikaArt's legends; `protChains()` keeps its plain sort because the palette colours follow it.
- Shared: `contactLine`, `resLabel`, `typeGroup`, `legends`, `symbol`, `readable`, dragging (`lineIndex` holds update
  functions so lines follow a dragged label), `panel()` (side panel), `svgText()` (export).
- Saving: `saveAs(ext, make, done)` (save dialog or prompt for the name). PowerPoint: `pptxBlob()` walks the live `#map` (positions from
  `getScreenCTM`, styles from `getComputedStyle`), groups stay `p:grpSp` named after the SVG id/class, paths through `pathSegs`/`arcCubics`;
  written with `zipStore` (stored zip, `crc32`). Halo copies (`.halo`), `.hl` and transparent rects are skipped.

## Testing

- Chromium and Playwright are installed: `require('playwright')`. Do not install them again.
- Write test scripts in the scratchpad, not in the repo.
- Serve ShikaMol and ShikaPlot side by side so `../shikaplot/` resolves: put a debug copy of ShikaMol
  (with `window.__stage = stage;`, see ShikaMol's CLAUDE.md) and this `index.html` under one folder as
  `shikamol/` and `shikaplot/`, and serve that folder with `python3 -m http.server`.
- Test structures from RCSB (reachable here): 1DSZ, 1TRO (two duplexes), 7TQB (RNA:DNA hybrid).
  When RCSB is blocked, the Biopython source package on PyPI (`pip download --no-binary :all: biopython`) has test
  structures in `Tests/PDB`: 1GBT (trypsin with the ligand GBS), 4CUP (ligand ZYB), 1LCD (protein–DNA). Without RCSB
  the CCD is not fetched, so ligand bonds are all single.
- Both scripts sit in a `{ … }` block, so a test cannot call their functions by name. Add an eval hook to the test copy
  (here just before the final `boot();`, in ShikaMol before the script's last `}`) and call `__ev('…')` from
  `page.evaluate`:
  ```js
  window.__ev = s => eval(s);
  ```
- To open data without ShikaMol, store a payload as localStorage `shikamol_dnamap:<id>` and open `?d=<id>`.
- Check that the script parses:
  ```bash
  node -e "const s=require('fs').readFileSync('index.html','utf8');[...s.matchAll(/<script>([\s\S]*?)<\/script>/g)].forEach(x=>new Function(x[1]))"
  ```

## Style

- Code comments in plain English, explaining why.
- The UI is Japanese with English through `L(ja, en)` (the language follows ShikaMol's setting `pdv_lang`).
- Keep everything in `index.html` for now (no build step). A library may be added later where it is really needed
  (for example RDKit.js for ligand drawings), after asking the owner.

## Plans (not started)

- Ligand diagrams, next steps: an optional 2D layout from RDKit.js for crowded ligands (ask the owner first);
  formal charges on the ligand (`chemLayout` takes a `charge` function; side chains pass `AA_Q`, `drawLig` passes none yet).
  A ligand with a cofactor or ions in one figure is done (ShikaMol's `#dnaMapWith`, `lig.parts`).
- Atom-level detail figures of base and side-chain recognition (templates for bases and the 20 side chains).
- Multi-strand nucleic acids: checked with stem-loops (1EHZ), a D-loop (7JY7), a Cas9 R-loop (5F9R), a transcription bubble
  (6ALH) and a four-way junction (3CRX). Not tried yet: other CRISPR systems (Cas12a), primer/template, helicase Y-forks.
- Left for later (the owner does not expect to use them as figures for now): triple helices and G-quadruplexes (a nucleotide
  has one partner in the data, so Hoogsteen third strands and tetrads are lost; 1BWG, 143D, 1KF1), and very large RNAs
  (the 50S subunit 1FFK did not finish in 3 minutes; where the time goes is not known).
- Renaming secondary-structure elements (α2 etc.) to match the literature.
- Licence: not chosen yet; ask the owner.
