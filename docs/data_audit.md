# Data audit, source notes, and reproducibility

## Source document

The curated values in this repository are transcribed from the author's 66-page BSc Bioinformatics dissertation:

*Understanding the Molecular Mechanisms and Therapeutic Potential of β-Secretase in Alzheimer's Disease: A Pathway towards Novel Treatment Strategies.*

The dissertation was submitted to Mahatma Gandhi University and acknowledges Manna Biotech, Hyderabad. Page references below refer to printed page numbers in the dissertation.

## Transcription map

| Repository file | Dissertation source | Contents |
|---|---|---|
| [BACE1_HUMAN_P56817.fasta](../sequences/BACE1_HUMAN_P56817.fasta) | Page 41, Table 2 | Human BACE1 FASTA sequence |
| [top_10_docking_results.csv](../results/top_10_docking_results.csv) | Page 60, Table 13 | Ten rows: ligand labels, affinity, RMSD upper/lower |
| [lead_interactions.csv](../results/lead_interactions.csv) | Page 59, Table 12 | Reported interacting atoms, distances, categories and interaction types |
| [methodology.md](methodology.md) | Pages 27, 29–39, 41–55 | Tools, procedures and selected reported parameters |
| [README.md](../README.md) | Abstract and results | Project summary and highlighted result |

## KEGG target-selection rationale

The author clarifies that KEGG pathway review informed target selection: BACE1 was selected because no alternative route was identified in the pathway context examined for the beta-secretase-dependent APP cleavage step. The dissertation's pathway discussion on printed page 19 records the phrase "with no other alternative pathway" while describing the role of BACE1 in APP processing.

The KEGG map ID and original pathway screenshot are not present in the supplied dissertation text. This repository records the author's clarification without inventing a pathway accession or overstating the statement as a universal biological fact.

## Source inconsistencies and cautions

1. **Ligand ID in interaction narrative:** Printed page 55 names ZINC001772602873 in the sentence describing contacts. The abstract (page 6), figure captions (pages 56–59), and Table 12 heading (page 59) identify ZINC000068205977. The interaction table is transcribed under its table/caption association, but the narrative conflict remains unresolved.
2. **Docking engine wording:** The objectives on page 27 mention AutoDock 4. The detailed method on pages 38–39 and result section on page 55 identify AutoDock Vina. This repository follows the specific engine stated in the detailed docking method/results and records the discrepancy.
3. **Compound counts:** The dissertation mentions 19 inhibitors plus five existing medicines (24 reference/derivative compounds) and separately reports screening/docking 525 ligands. The exact library-generation trail connecting these counts is not fully specified.
4. **Grid dimensions:** Page 54 describes an approximate 21 × 25 × 22 Å grid; page 39 gives more precise dimensions (21.39325263 × 25.723803836 × 22.8707547484 Å). Both descriptions appear in the source; the precise page 39 values are tabulated in the methodology.
5. **Repeated ligand IDs in Table 13:** The reported top-ten table contains repeated ZINC IDs at different scores. These rows have been retained as printed. It is not established whether they represent alternate poses, repeated runs, or a transcription issue.
6. **Ligand atom naming:** Table 12 uses the ligand atom/residue label UNK1. That label is preserved rather than renamed or chemically interpreted.

## Reproducibility status

This repository is currently **documentation-first**. The dissertation provides selected summary values and method descriptions, but the following original computational artefacts have not yet been supplied:

- Original receptor structure and prepared receptor PDB/PDBQT.
- Original SDF ligand/reference compound library and prepared ligand files.
- Original PyRx project/session, Vina configuration, log files and complete output.
- Raw docking scores for all 525 ligands.
- Complete alignment, phylogeny, motif/domain analysis output files and the exact input sequence set.
- Original figure image files as standalone assets.

Therefore, this repository cannot yet recreate the exact historical 525-ligand screen end-to-end. The CSV files are **transcriptions of reported tables**, not raw AutoDock output files.

Any later reconstructed workflow must be identified as a new reproduction/follow-up and should record software versions, input checksums, receptor preparation, ligand preparation, grid parameters, random seeds where applicable, and full logs.

## Interpretation boundaries

- A Vina affinity estimate is not an experimentally measured binding constant.
- Docking rank alone does not demonstrate enzyme inhibition or selectivity.
- No in-vitro, in-vivo, toxicology, pharmacokinetic, or clinical validation is documented in the source dissertation.
- The reported lead is therefore a computationally prioritized candidate, not a proven medicine.

## Transcription policy

Numbers and labels are retained as reported, including apparent inconsistencies. Corrections or reinterpretations should be made only after checking original docking files, source figures, or other primary records.
