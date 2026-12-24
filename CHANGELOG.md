# Changelog

All notable changes to this project are listed here. The versions follow the GitHub releases of this repository.

## [2.0.0] - December 2026

Version 2 adds plasmid context to the v1 analysis. The v1 files (RGI/CARD results, QUAST quality control, presence/absence matrix, Figure 1, Figure 2 and the v1 report) were not changed.

### Added

- `plasmid_analysis/` folder with the v2 tables, raw tool outputs and plasmid results.
- MOB-recon (MOB-suite 3.1.9+galaxy0) run on the ten assemblies (usegalaxy.eu, 22 December 2026). Raw `contig_report.txt` and `mobtyper_results.txt` outputs are in `plasmid_analysis/mob-recon_outputs/`.
- NCBI AMRFinderPlus (4.2.7+galaxy0, database amrfinderplus_V4.2_2026-05-15.1) run on the ten assemblies (usegalaxy.eu, 23 December 2026). Raw tabular outputs are in `plasmid_analysis/AMRfinder_outputs/`.
- Tables in `plasmid_analysis/tables/`:
  - `plasmid_summary.csv`: plasmids per genome (number, total size, predicted mobility).
  - `amr_location.csv`: chromosome or plasmid location of all 563 RGI hits.
  - `plasmid_amr_genes.csv`: the 29 RGI hits located on plasmids, with cluster ID, replicon type and predicted mobility.
  - `plasmid_amr_summary.csv`: number of RGI hits on each of the six plasmids that carry AMR-associated genes.
  - `singletons_v2.csv`: the 11 genes detected by RGI in only one genome, with chromosome or plasmid location and AMRFinderPlus comparison.
  - `perfect_vs_strict.csv`: Perfect and Strict RGI hits per genome.
- `figures/perfect_vs_strict.png` (Figure 3): Perfect and Strict RGI hits per genome.
- `figures/plasmids_per_genome.png` (Figure 4): plasmids per genome by predicted mobility.
- `report/final_report_v2.pdf`: written report for v2.
- This `CHANGELOG.md`.

### Changed

- `README.md` now covers v1 and v2: added a versions table, v2 objectives, tools, workflow, findings, limitations, references and reproduction steps, and the new repository structure.
- The v1 limitation "Plasmids, mobile genetic elements and sequence types were not analysed" now reads "Sequence types and phylogeny were not analysed", because plasmids were analysed in v2. Mobile genetic elements other than plasmids remain unanalysed and are listed as a v2 limitation.

### Results added in v2

- 26 plasmids were reconstructed in nine of the ten genomes; EC10 had none. Predicted mobility: 9 conjugative, 14 mobilizable, 3 non-mobilizable.
- Of the 563 RGI hits, 534 were on chromosomal contigs and 29 on plasmid contigs (six plasmids in five genomes).
- Ten of the 11 genes that RGI detected in only one genome were matched in the AMRFinderPlus output. qacJ (EC07) was not matched.

### Work log

- 22 December 2026: Perfect vs Strict pivot table and Figure 3; MOB-recon run.
- 23 December 2026: MOB-recon outputs imported; AMRFinderPlus run; Singletons_v2 comparison.
- 24 December 2026: Plasmid_Summary and Figure 4; AMR_Location and Plasmid_AMR_Genes tables.

## [1.0.0] - December 2026

Initial release (GitHub release tag `dataset`; Zenodo version DOI 10.5281/zenodo.25104760).

- Ten complete E. coli RefSeq assemblies downloaded from NCBI (4 December 2026).
- Assembly quality assessed with QUAST 5.3.0+galaxy3.
- AMR-associated genes detected with RGI 6.0.5+galaxy2 and CARD card_4_0_1 (563 hits, 76 unique genes).
- Presence/absence matrix, Figure 1 (unique genes per genome) and Figure 2 (heatmap of the 30 variable genes).
- Written report (`report/final_report.pdf`).
