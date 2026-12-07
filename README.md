# BACE1 Virtual Screening and Molecular Docking

**A computational drug-discovery study of potential beta-secretase 1 (BACE1) inhibitors in the context of Alzheimer's disease.**

This repository documents methods and selected results from the author's BSc Bioinformatics dissertation, *Understanding the Molecular Mechanisms and Therapeutic Potential of β-Secretase in Alzheimer's Disease: A Pathway towards Novel Treatment Strategies*. It is a portfolio presentation of the reported academic work; the original docking calculations have not yet been independently rerun here.

## Project overview

| Item | Reported information |
|---|---|
| Target | Beta-secretase 1 (BACE1) |
| UniProt accession | [P56817](https://www.uniprot.org/uniprotkb/P56817/entry) |
| Structure identifier | [PDB 4B05](https://www.rcsb.org/structure/4B05) |
| Compounds reported screened | 525 |
| Docking environment | PyRx / AutoDock Vina |
| Visualization | BIOVIA Discovery Studio 2024 |
| Best reported docking affinity | −11.4 kcal/mol |
| Top-ranked reported compound | ZINC000068205977 |

> **Scientific interpretation:** A docking score is a computational scoring estimate. It does not prove biochemical inhibition, safety, efficacy, or clinical benefit. The reported compound is a computationally prioritized hit, not a validated drug.

## Objectives

1. Analyze BACE1 protein sequence and physicochemical characteristics.
2. Examine secondary structure, motifs, patterns and domains.
3. Perform protein sequence similarity search, multiple sequence alignment and phylogenetic analysis.
4. Retrieve and inspect the BACE1 structural model/reference structure.
5. Conduct virtual screening and molecular docking of candidate compounds.
6. Visualize and inspect protein–ligand interactions.

## Reported workflow

~~~mermaid
flowchart TD
    A[Retrieve BACE1 sequence: UniProt P56817] --> B[Sequence and proteomic analysis]
    B --> C[BLASTP / PDB structure reference: 4B05]
    C --> D[Multiple sequence alignment and phylogeny]
    D --> E[Protein preparation and binding-site inspection]
    F[Reference inhibitors and medicines] --> G[Compound collection using PubChem and ZINC]
    E --> H[Virtual screening and docking in PyRx / AutoDock Vina]
    G --> H
    H --> I[Rank reported docking poses]
    I --> J[Visualize interactions in Discovery Studio]
    J --> K[Prioritize candidates for experimental follow-up]
~~~

This diagram summarizes the methods described in the dissertation. It is not an executable pipeline.

## Key reported result

The dissertation abstract and docking table identify **ZINC000068205977** as the top-ranked compound, with a reported AutoDock Vina binding affinity of **−11.4 kcal/mol**.

The ten rows reported in dissertation Table 13 and the contacts reported in Table 12 are transcribed into separate CSV files. Original raw docking outputs have not yet been supplied.

## Original dissertation result figures

The figures below are the original images extracted from the supplied dissertation. They are displayed directly in this README.

### Protein sequence and proteomic analysis

**Figure 1 — SOPMA secondary-structure probability plot**

![Figure 1 — SOPMA secondary-structure probability plot](figures/figure_01_sopma_secondary_structure.jpg)

**Figure 2 — GOR secondary-structure prediction**

![Figure 2 — GOR secondary-structure prediction](figures/figure_02_gor_secondary_structure.jpg)

**Figure 3 — Motif prediction**

![Figure 3 — Motif prediction](figures/figure_03_motif_prediction.jpg)

**Figure 4 — Sequence similarity of selected species**

![Figure 4 — Sequence similarity of selected species](figures/figure_04_sequence_similarity.jpg)

**Figure 5 — Clustal Omega phylogram**

![Figure 5 — Clustal Omega phylogram](figures/figure_05_clustal_omega_phylogram.jpg)

### Structure visualization and validation

**Figure 6 — BACE1 structure with ligand**

![Figure 6 — BACE1 structure with ligand](figures/figure_06_bace1_structure_with_ligand.jpg)

**Figure 7 — Ramachandran plot**

![Figure 7 — Ramachandran plot](figures/figure_07_ramachandran_plot.jpg)

**Figure 8 — Ligand–protein interaction**

![Figure 8 — Ligand–protein interaction](figures/figure_08_ligand_protein_interaction.jpg)

### Virtual screening and docking results

**Figure 9 — 3D structure of the selected ligand ZINC000068205977**

![Figure 9 — 3D structure of ZINC000068205977](figures/figure_09_top_ligand_3d_structure.jpg)

**Figure 10 — Docking representation of ZINC000068205977 with BACE1 (PDB 4B05)**

![Figure 10 — Docking representation of ZINC000068205977 with BACE1](figures/figure_10_docking_representation.jpg)

**Figure 11 — Closer view of the docking representation**

![Figure 11 — Closer view of the docking representation](figures/figure_11_closeup_docking_representation.jpg)

**Figure 12 — Hydrophobicity of the protein–ligand complex**

![Figure 12 — Hydrophobicity of the protein–ligand complex](figures/figure_12_protein_ligand_hydrophobicity.jpg)

**Figure 13 — 2D interaction of BACE1 with ZINC000068205977**

![Figure 13 — 2D interaction of BACE1 with ZINC000068205977](figures/figure_13_2d_protein_ligand_interaction.jpg)

## Reproducibility and limitations

The current portfolio repository is documentation-first. To reproduce the exact historical screen, we still need the original receptor and ligand input files, prepared PDBQT files, PyRx project/session, AutoDock Vina configuration/logs, and complete scores for the 525-compound library.

Any new scripts or reruns added later will be labelled as a reconstruction or follow-up analysis, not as software used in the original internship/project.

A docking score alone does not establish inhibitor activity. Experimental biochemical and biological validation would be required to test the reported candidate.

## Source

M. K. Aysha Meharin, *Understanding the Molecular Mechanisms and Therapeutic Potential of β-Secretase in Alzheimer's Disease: A Pathway towards Novel Treatment Strategies*, BSc Bioinformatics dissertation submitted to Mahatma Gandhi University. The dissertation acknowledges Manna Biotech, Hyderabad, and project guidance from Dr. Manne Munikumar.

See the dissertation's abstract and methods/results sections for the source of the reported values. The complete dissertation is not included in this public repository.

## Supplementary molecular visualizations

These two additional PNG screenshots were supplied separately from the numbered dissertation figures. They are retained as supplementary project visuals and displayed at their original PNG resolution. The exact docking session and ligand identifier are not available in the image files, so no specific compound is attributed to them.

### Supplementary view 1 — Overall BACE1 molecular structure

![Overall BACE1 molecular structure](figures/supplementary_bace1_structure_overview.png)

This overview shows the molecular model in a full-structure view. It provides context for the overall arrangement of the protein model and the location of the region examined more closely in the following image.

### Supplementary view 2 — Close-up of the molecular binding region

![Close-up of the molecular binding region](figures/supplementary_binding_site_closeup.png)

This closer view shows the local atomic environment, including labelled atoms and bonds around the central molecular structure. It is useful for visually inspecting the binding-region representation; the screenshot alone does not establish specific residue contacts, binding strength, or ligand identity.
