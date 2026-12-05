# Methodology (as reported)

This document organizes the methods described in the author's BSc Bioinformatics dissertation. It records what the source says; it does not claim that each historical computation has been independently repeated.

## 0. Pathway-based target selection (KEGG review)

The author clarifies that KEGG pathway review was used during target selection. In the pathway context examined for the project, no alternative route was identified for the beta-secretase-dependent APP cleavage step; BACE1 was therefore selected as the docking target. The dissertation's pathway discussion on printed page 19 states that BACE1 is involved in APP cleavage to form sAPPβ and CTFβ, which is then processed by gamma-secretase to produce Aβ40/Aβ42.

This is the project's original rationale, not a general assertion that BACE1 is the only biological route in every form of APP processing. The supplied dissertation text does not state a KEGG map identifier or reproduce the KEGG diagram, so this section records the author's clarification. The exact pathway ID or source screenshot can be added if recovered.

## 1. BACE1 sequence retrieval

- Target protein: beta-secretase 1 (BACE1).
- UniProt accession: **P56817** (human BACE1).
- The dissertation reports a sequence length of 501 amino acids.
- The sequence transcribed from the dissertation's Table 2 is stored in [BACE1_HUMAN_P56817.fasta](../sequences/BACE1_HUMAN_P56817.fasta).

## 2. Proteomic and sequence analysis

| Analysis | Tool/resource reported | Purpose |
|---|---|---|
| Physicochemical properties | ExPASy ProtParam | Molecular weight, theoretical pI, amino-acid composition and related properties |
| Secondary structure | SOPMA | Alpha helix, extended strand and random-coil prediction |
| Secondary structure | GOR | Additional secondary-structure prediction |
| Pattern prediction | PROSITE | Protein family patterns and functional signatures |
| Motif search | MOTIF Search (GenomeNet/KEGG) | Motif identification |
| Domain analysis | Pfam / InterPro | Protein family and domain matches |
| Sequence similarity | BLASTP | Similar protein sequences / structural reference search |
| Multiple sequence alignment | Clustal Omega | Alignment of selected homologous sequences |
| Phylogenetic analysis | Clustal Omega | Phylogram from the selected sequence set |

The dissertation reports two PROSITE pattern IDs: PS51767 (PEPTIDASE_A1) and PS00141 (ASP_PROTEASE). It also reports a beta-secretase-like domain match (cd05473) spanning residues 72–437.

### Reported physicochemical properties

| Property | Reported value |
|---|---:|
| Sequence length | 501 amino acids |
| Molecular weight | 55,763.79 Da |
| Theoretical pI | 5.31 |
| Instability index | 44.23 |
| Aliphatic index | 88.14 |
| GRAVY | −0.064 |

### Reported secondary-structure predictions

| Method | Alpha helix | Extended strand | Random coil |
|---|---:|---:|---:|
| SOPMA | 14.77% | 24.15% | 61.08% |
| GOR | 14.97% | 27.54% | 57.48% |

Values above are transcribed from the dissertation, not recalculated.

## 3. Structure retrieval and validation

- Structure identifier reported: **PDB 4B05**.
- The dissertation states that BLASTP was used in relation to PDB 4B05 and that the structure was retrieved from the Protein Data Bank.
- Visualization and protein preparation are attributed to BIOVIA Discovery Studio 2024.
- The report describes adding polar hydrogens and removing water and other heteroatoms before saving a prepared PDB structure.
- Structure validation is reported using ADIT/PROCHECK Ramachandran statistics.

| Ramachandran region | Residues | Percentage |
|---|---:|---:|
| Most favoured | 278 | 89.1% |
| Additional allowed | 33 | 10.6% |
| Generously allowed | 1 | 0.3% |
| Disallowed | 0 | 0.0% |
| Total | 312 non-glycine/non-proline residues | 100.0% |

The source also separately lists 371 total residues in the plot statistics, including glycine, proline and end residues.

## 4. Reference compounds and ligand collection

The dissertation lists five existing Alzheimer's medicines as reference compounds: donepezil, galantamine, rivastigmine, memantine and tacrine. It describes retrieval of compound information from DrugBank and PubChem and use of canonical SMILES for substructure searching.

The dissertation describes using ZINC20 to retrieve ligand substructures/compounds. It mentions 19 BACE1 inhibitors and five existing medicines (24 reference/derivative compounds), and separately reports a library of 525 ligands/compounds for docking. The exact expansion or filtering steps connecting these counts are not fully specified in the source.

## 5. Protein and ligand preparation

The reported protein preparation used BIOVIA Discovery Studio 2024. The dissertation states that polar hydrogens were added and waters and other heteroatoms were removed.

Ligands/substructures were obtained in SDF format and prepared using BIOVIA Discovery Studio and PyRx. The report mentions AutoDock 4 and AutoDock Vina in the software description; the detailed docking section and reported binding-affinity results specifically identify **AutoDock Vina**.

## 6. Virtual screening and molecular docking

- Platform: PyRx.
- Docking engine identified in the detailed method/results: AutoDock Vina.
- Number of compounds reported docked: 525.
- Binding-site residues named in the dissertation include ASP32, SER35, TRP76, ASP228, THR231, GLY11, GLN12, LEU30, PHE108 and ILE118.

### Reported grid settings

| Parameter | Value |
|---|---:|
| Centre X | 5.01213496558 |
| Centre Y | −1.41552542637 |
| Centre Z | −22.1548441668 |
| Size X | 21.39325263 Å |
| Size Y | 25.723803836 Å |
| Size Z | 22.8707547484 Å |
| Exhaustiveness | 50 |
| Population size (as written in the dissertation) | 525 |

The abstract and Table 13 identify ZINC000068205977 as the best-ranked compound with a reported binding affinity of −11.4 kcal/mol.

## 7. Interaction analysis

The dissertation describes visualization of the docked protein–ligand complex using Discovery Studio. Table 12 reports hydrogen-bond, halogen and hydrophobic/pi-alkyl contacts. The pairwise values are transcribed in [lead_interactions.csv](../results/lead_interactions.csv).

**Identifier discrepancy:** The interaction paragraph on printed page 55 mentions ZINC001772602873, while the abstract, figure caption and Table 12 heading associate the highlighted lead/interaction analysis with ZINC000068205977. This conflict is preserved and discussed in [data_audit.md](data_audit.md), rather than resolved by assumption.

## 8. Interpretation

The reported docking affinity is a computational ranking output. It should be interpreted as a prioritization signal for additional study, not as an experimental inhibition constant or evidence of clinical effectiveness. The dissertation itself notes that in-vitro and in-vivo validation would be needed.
