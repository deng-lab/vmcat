# vmcat

**Viral Metabolic Gene Provenance & Phylogeny Reference Dataset (`v1.0.0`)**

## Overview

`vmcat` provides versioned nucleotide and protein sequences, two-stage viral-vector screening thresholds, deduplicated read-depth and junction-spanning read summaries, and a 166-leaf maximum-likelihood phylogeny for phage-encoded bile salt hydrolase (*cbh*, EC 3.5.1.24) loci identified from human fecal virus-like particle (VLP) metagenomes (derived from `PRJEB53547`, DOI `10.1038/s43018-023-00669-x`) and the Unified Human Gastrointestinal Virome (UHGV v1.0).

## Contents (26 files + `SHA256SUMS.txt` + `MANIFEST.tsv`)

### `01_lead_contigs/`
- `lead_cbh_phage_contigs.fna` — Two viral-vector-verified temperate phage contigs carrying full-length *cbh* (EC 3.5.1.24):
  - `AZJ1_V__NODE_94_length_30774_cov_59.433936-cat_1` (30,774 bp; median deduplicated VLP depth 167x; geNomad viral score 0.972, 9 hallmarks, CheckV 79.6% complete, 0% contamination; 100% nt/aa identical to *Enterococcus faecium* FAIR-E 345 *bsh*, GenBank `AY260046`; 1,813 bp net insertion vs. empty-slot sister phage `OP745419`; 87 spanning reads >=30 bp and 33 bridging pairs across the seam at position 21,058).
  - `G23J_8062V__NODE_17_length_41882_cov_3.759902-cat_1` (41,882 bp; median deduplicated VLP depth 18x; CheckV 100% complete; 85.5% PHROG phage genes; 9 spanning reads >=30 bp and 3 bridging pairs at `cbh_start_6282`; recovered at 99.37% breadth by competitive read mapping in a third patient).
- `AZJ1_cbh_protein.faa`, `AZJ1_cbh_cds.fna` — 324 aa protein and 975 bp CDS of the lead *cbh* gene.
- `AZJ1_predicted_cds.faa`, `G23J_predicted_cds.faa` — Predicted protein sets across both phage contigs.
- `OP745419_sister_collinearity.json`, `AZJ1_gc_profile.json` — 9-block BLAST collinearity against empty-slot sister phage `OP745419` and 200 bp window GC profile (29.2% insertion vs. 35.1% backbone).
- `read_depth_summary_dedup.json`, `junction_seam_dedup.json` — Deduplicated VLP read-depth and seam-spanning overhang counts (20–70 bp) versus four internal backbone controls.

### `02_screening_thresholds/`
- `screening_thresholds_and_summary.json` — Machine-readable summary distinguishing **Gate 1a contig-level thresholds** (`>=25 kb`, `>=50%` PHROG phage genes, median CheckAMG V-score `>=8.0`; 2/12 pilot contigs passing out of 160,352 proteins screened for 16 non-*cbh* candidate enzymes + *cbh* positive control across six pathways) from **Gate 1b junction-read verification** (applied to the 2 Gate 1a passers: 2/2 confirmed), plus cohort read-level prevalence (`3/157` VLP libraries, `3/53` assignable patients across 2 centers; `2/157` libraries with *attP* excision junctions) and UHGV v1.0 catalog counts (`873,994` genomes -> `59` substrate hits -> `10` genomes / `7` vOTUs / `5` DTR-closed).
- `vector_gate_12_pilot_contigs.{tsv,json}` — Per-contig PHROG fraction and CheckAMG median V-score for all 12 candidate contigs passing functional homology (2 passing *cbh* temperate phages, 2 short unassignable *cbh* fragments, and 8 bacterial-DNA butyrate-module contigs).
- `uhgv_59_bsh_candidates_meta.tsv`, `uhgv_vector_gate_summary.json` — Metadata and vector-gate outcomes for UHGV v1.0 BSH hits.

### `03_phylogeny_166leaf/`
- `bsh_166leaf_aligned.faa` (166 sequences) & `bsh_166leaf_trimmed.faa` (166 sequences x 274 amino-acid sites) — MAFFT alignment and trimmed matrix spanning nine bacterial families and viral clades.
- `bsh_166leaf_ml.treefile`, `bsh_166leaf_consensus.contree`, `bsh_166leaf_iqtree_report.txt` — IQ-TREE maximum-likelihood and consensus trees.
- `bsh_166leaf_au_candidates.trees` — Five candidate Newick trees (`H0`–`H4`) evaluated by IQ-TREE AU test.
- `bsh_166leaf_au_hypotheses.tsv` — Explicit definition table mapping `H0`–`H4` to topology constraints and `p_AU`.
- `bsh_166leaf_au_test.tsv`, `bsh_166leaf_au_report.txt` — Approximately Unbiased (AU) topology test outputs rejecting original-label viral monophyly (`H1 p_AU = 1.48e-11`, `H4 p_AU = 2.29e-4`).

## Verification

```bash
sha256sum -c SHA256SUMS.txt
```

## License

Data released under [CC BY 4.0](LICENSE).
