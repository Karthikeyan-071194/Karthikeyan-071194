# PlasmidBench

A SnapGene-style molecular biology workbench in a single, dependency-free HTML file.
Open `index.html` in any modern browser — no build step, no server, no network access needed.

```bash
# option 1: just open it
open index.html            # macOS
xdg-open index.html        # Linux

# option 2: serve it
npx http-server . -p 8080  # then visit http://localhost:8080
```

## Features

**Views**
- Circular plasmid map (SVG) with colored feature arcs, leader-line labels, and restriction-site ticks (unique / ≤2 cutters / none)
- Linear map with strand-aware feature arrows and a base-pair ruler
- Annotated sequence view: 60 bp lines, position numbers, complement strand, feature underlines, in-frame translation of the selection

**Editing**
- Click / Shift-click range selection; type A/C/G/T to insert at the caret, Backspace/Delete to remove
- Insert, delete, reverse-complement, and copy arbitrary ranges; features shift or drop automatically
- Full undo/redo (Ctrl+Z / Ctrl+Y) and a timestamped history log
- Circular ↔ linear topology toggle

**Analysis**
- 44-enzyme restriction library (IUPAC-aware, both strands, origin-spanning sites on circular maps), unique-cutter filter, and multi-enzyme digest simulation with fragment sizes
- ORF finder across all 6 frames with protein translation and one-click "add as feature"
- Primer manager: binding-site search on both strands, Tm (Wallace / %GC rule), GC%
- GC-content plot (40 bp sliding window); live selection stats (GC, Tm, molecular weight) in the status bar
- Find with IUPAC degenerate codes, Go-to-position

**Files**
- Import GenBank (`.gb`) with features, or FASTA / plain text
- Export GenBank (LOCUS / FEATURES / ORIGIN) and FASTA

## Notes

The bundled `pBench-Demo` plasmid is **synthetic**: its layout mimics a typical
cloning vector (ori, AmpR, lac/T7 promoters, MCS, reporter, KanR), and the T7
promoter and MCS restriction sites are real motifs, but the filler sequence is
deterministically generated — don't order primers against it. Import your own
GenBank/FASTA files for real work.
