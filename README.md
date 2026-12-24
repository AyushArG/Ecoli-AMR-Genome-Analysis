# Comparative analysis of antimicrobial resistance-associated genes in Escherichia coli genomes

## Author
**Ayush Gupta**  
BSc Undergraduate (Life Sciences) | Independent Bioinformatics Proejct

ORCID: [0009-0008-4310-7410](https://orcid.org/0009-0008-4310-7410)  
Zenodo DOI: [10.5281/zenodo.25104760](https://doi.org/10.5281/zenodo.25104760)


## Summary

This project screens ten publicly available Escherichia coli genome assemblies from NCBI for known antimicrobial resistance (AMR)-associated genes. Assembly quality was summarised with QUAST, and genes were identified with RGI (Resistance Gene Identifier) using the CARD database, run on Galaxy. The detected genes were compared across the ten genomes in a presence/absence matrix.

Version 2 (v2) adds plasmid context. Plasmids were reconstructed and typed with MOB-suite (MOB-recon) on the same ten assemblies, and each RGI hit was assigned to a chromosomal or plasmid contig. The 11 genes that RGI detected in only one genome were also compared with the output of NCBI AMRFinderPlus.

This is a computational analysis of public data. A gene detected in a genome is not proof that the isolate is resistant to an antibiotic, and a predicted plasmid mobility is not proof that the plasmid transfers. No laboratory testing was done.

## Versions

| Version | Content | GitHub release | Zenodo |
|---|---|---|---|
| v1 | RGI/CARD screening of ten assemblies, QUAST quality control, presence/absence matrix | `dataset` | [10.5281/zenodo.25104760](https://doi.org/10.5281/zenodo.25104760) |
| v2 (v2.0.0) | Plasmid reconstruction and typing (MOB-recon), chromosome or plasmid location of all 563 RGI hits, AMRFinderPlus comparison of 11 single-genome genes | `v2.0.0` | [10.5281/zenodo.25601229](https://doi.org/10.5281/zenodo.25601229) |

DOI for all versions: [10.5281/zenodo.25104759](https://doi.org/10.5281/zenodo.25104759). The v1 files were not changed. See `CHANGELOG.md` for the list of changes.

## Research question

v1: Which known antimicrobial resistance-associated genes are detected in a selected set of ten E. coli genome assemblies, and how do the detected gene profiles differ between isolates?

v2: Are the detected genes located on the chromosome or on plasmids, and which types of plasmids carry them?

## Objectives

v1:
- Select ten E. coli genome assemblies from NCBI and record their accessions and metadata.
- Assess assembly statistics with QUAST.
- Screen the assemblies for AMR-associated genes with RGI and the CARD database.
- Build a gene-by-genome presence/absence matrix.
- Visualise the results in a bar chart and a heatmap.

v2:
- Reconstruct and type plasmids in the ten assemblies with MOB-suite.
- Summarise plasmids per genome (number, size and predicted mobility).
- Assign each of the 563 RGI hits to a chromosomal or plasmid contig.
- Describe the plasmids that carry AMR-associated genes.
- Compare the 11 RGI single-genome genes with AMRFinderPlus output.

## Dataset

Ten Escherichia coli genome assemblies were selected from NCBI. The search was filtered to organism Escherichia coli, assembly level Complete, and annotated genomes. RefSeq records (accessions starting GCF_), which are NCBI's curated versions of the assemblies, were used for all ten. Ten assemblies were chosen from the filtered results; this was not a random sample. Isolates were not selected by resistance phenotype, and no susceptibility data were used. The set includes reference strains and strains from different sources, so it does not represent E. coli as a whole. The same ten assemblies were used in v1 and v2.

Assemblies were downloaded on 4 December 2026. Source metadata are incomplete for several isolates, and missing values are marked "not reported" in `data/genome_metadata.csv`.

| Sample_ID | Assembly accession | Strain | Assembly level |
|---|---|---|---|
| EC01 | GCF_024300685.1 | 2003-3014 | Complete |
| EC02 | GCF_003697165.2 | ATCC 11775 (DSM 30083) | Complete |
| EC03 | GCF_003018455.1 | 97-3250 | Complete |
| EC04 | GCF_002853715.1 | 14EC020 | Complete |
| EC05 | GCF_000210475.1 | ETEC H10407 | Complete |
| EC06 | GCF_000019645.1 | SMS-3-5 | Complete |
| EC07 | GCF_000013265.1 | UTI89 | Complete |
| EC08 | GCF_000010385.1 | SE11 | Complete |
| EC09 | GCF_000008865.2 | O157:H7 str. Sakai | Complete |
| EC10 | GCF_000005845.2 | K-12 substr. MG1655 | Complete |

## Tools and versions

### v1

| Step | Tool | Version / settings |
|---|---|---|
| Assembly source | NCBI Datasets / Assembly | Downloaded 4 December 2026 |
| Platform | Galaxy | usegalaxy.org (galaxy-main.usegalaxy.org) |
| Assembly quality | QUAST | 5.3.0+galaxy3. Type of assembly: genome; no reference genome; type of organism: prokaryotes (default); minimum contig length 500 bp; gene prediction, rRNA finding and BUSCO off. All other parameters as on the Galaxy job details page |
| AMR gene detection | RGI Main (Resistance Gene Identifier) | 6.0.5+galaxy2 |
| AMR database | CARD | card_4_0_1 (cached copy in Galaxy) |
| RGI settings | | Homolog models only; input type contig; ORF finding with Prodigal; alignment with DIAMOND; loose hits, nudged hits and low-quality mode off |
| Curation, matrix and figures | Google Sheets | Tables, presence/absence matrix, bar chart and heatmap |

Galaxy tool IDs:
- `toolshed.g2.bx.psu.edu/repos/iuc/quast/quast/5.3.0+galaxy3`
- `toolshed.g2.bx.psu.edu/repos/tcollins/rgi_main/rgi_main/6.0.5+galaxy2`

Raw tool outputs were kept unchanged in `amr_analysis/raw_tool_outputs/`. Only Perfect and Strict hits were present in the RGI output (563 hits in total across the ten genomes).

### v2

| Step | Tool | Version / settings |
|---|---|---|
| Platform | Galaxy | usegalaxy.eu |
| Plasmid reconstruction and typing | MOB-recon (MOB-suite) | 3.1.9+galaxy0, run on 22 December 2026. Input nucleotide FASTA; unicycler_contigs and run_overhang on; primary cluster distance 0.06; secondary cluster distance 0.025; maximum plasmid size 450000 bp. All other parameters as on the Galaxy job details page |
| Comparison of single-genome genes | NCBI AMRFinderPlus | 4.2.7+galaxy0, database amrfinderplus_V4.2_2026-05-15.1, run on 23 December 2026. Input nucleotide FASTA; organism Escherichia; plus on; ident_min -1.0; coverage_min 0.5; translation table 11 |
| Tables and figures | Microsoft Excel | Formulas, pivot table and charts |

Galaxy tool IDs:
- `toolshed.g2.bx.psu.edu/repos/nml/mob_suite/mob_recon/3.1.9+galaxy0`
- `toolshed.g2.bx.psu.edu/repos/iuc/amrfinderplus/amrfinderplus/4.2.7+galaxy0`

The RGI results used in v2 are the unchanged v1 results (RGI 6.0.5+galaxy2, CARD card_4_0_1).

## Workflow

### v1

1. Selected ten complete, annotated E. coli RefSeq assemblies on NCBI and downloaded the genomic FASTA files and NCBI metadata (4 December 2026).
2. Uploaded the ten FASTA files to Galaxy (usegalaxy.org) as one collection.
3. Ran QUAST on the collection to get assembly statistics (total length, number of contigs, N50, GC content).
4. Ran RGI Main with the CARD database on the same collection. Output: one tabular file and one JSON file per genome.
5. Imported each RGI table into Google Sheets, one tab per genome (EC01 to EC10). A full untouched copy of each table was kept in a separate tab (EC01_ to EC10_). In the working tabs, only Cut_Off, Best_Hit_ARO, Drug_Class, Resistance_Mechanism and AMR_Gene_Family were kept, and a Sample_ID column was added.
6. Copied the QUAST statistics into the QC tab and the NCBI metadata into the Key tab. Missing metadata are marked "not reported".
7. Combined the ten tables into one list (All_hits tab, 563 hits).
8. Listed each unique gene name once (76 genes) and built a presence/absence matrix: 1 means the gene was reported at least once in that genome, 0 means it was not reported.
9. Figure 1: bar chart of the number of unique genes detected per genome.
10. Figure 2: heatmap of the 30 genes that were not detected in all ten genomes.
11. Exported the main tables as CSV files.

### v2

The v2 work was done in a copy of the v1 workbook, in Excel, with new tabs added.

1. Built a pivot table of Perfect and Strict hits per genome from the All_hits tab (22 December 2026) and made Figure 3 from it.
2. Ran MOB-recon on the ten assemblies (22 December 2026). Two outputs were used: `contig_report.txt` (chromosome or plasmid status of each contig) and `mobtyper_results.txt` (one row per reconstructed plasmid). Both were imported into Excel (MOB_Contigs and MOB_Plasmids tabs, 23 December 2026) with all columns unchanged.
3. Ran AMRFinderPlus on the ten assemblies (23 December 2026). The ten tabular outputs were imported as separate tabs, a Sample_ID column was added, and the tabs were combined in one tab (AMRFinder_check, 340 rows). All other columns were unchanged.
4. Compared the 11 RGI single-genome genes with the AMRFinderPlus output (Singletons_v2 tab, 23 December 2026).
5. Built a plasmid summary per genome (Plasmid_Summary tab): number of plasmids, total plasmid size, and number of conjugative, mobilizable and non-mobilizable plasmids. Figure 4 was made from this table (24 December 2026).
6. Matched each of the 563 RGI hits to its contig and to the chromosome or plasmid status of that contig in MOB_Contigs, using the key Sample_ID plus contig ID (AMR_Location tab, 24 December 2026).
7. Filtered the 29 hits located on plasmids (Plasmid_AMR_Genes tab) and added plasmid cluster ID, replicon type and predicted mobility from MOB_Contigs and MOB_Plasmids (24 December 2026).
8. Exported the main tables as CSV files and the charts as PNG files.

## Repository structure

```
Ecoli-AMR-Genome-Analysis/
├── README.md
├── CHANGELOG.md
├── data/
│   ├── genome_metadata.csv
│   └── ncbi_metadata/
├── quality_control/
│   ├── assembly_quality.csv
│   └── quast_reports/
├── amr_analysis/
│   ├── raw_tool_outputs/
│   ├── amr_gene_summary.csv
│   └── all_amr_hits.csv
├── plasmid_analysis/
│   ├── tables/
│   ├── AMRfinder_outputs/
│   └── mob-recon_outputs/
│       ├── contig_report/
│       └── mobtyper_results/
├── figures/
│   ├── genes_per_isolate.png
│   ├── gene_presence_absence_heatmap.png
│   ├── perfect_vs_strict.png
│   └── plasmids_per_genome.png
└── report/
    ├── final_report.pdf
    └── final_report_v2.pdf
```

- `data/`, `quality_control/`, `amr_analysis/`, `figures/genes_per_isolate.png`, `figures/gene_presence_absence_heatmap.png` and `report/final_report.pdf`: v1 files, unchanged.
- `plasmid_analysis/tables/`: CSV exports of the v2 Excel tabs: `plasmid_summary.csv`, `plasmid_amr_genes.csv`, `plasmid_amr_summary.csv`, `amr_location.csv`, `singletons_v2.csv` and `perfect_vs_strict.csv`.
- `plasmid_analysis/AMRfinder_outputs/`: raw AMRFinderPlus tabular outputs (one file per genome), unchanged.
- `plasmid_analysis/mob-recon_outputs/`: raw MOB-recon `contig_report.txt` and `mobtyper_results.txt` outputs (one file per genome), unchanged.
- `figures/perfect_vs_strict.png` (Figure 3) and `figures/plasmids_per_genome.png` (Figure 4): v2 figures.

Raw tool output files are named by NCBI assembly accession (GCF_...). The accession for each Sample_ID (EC01 to EC10) is given in the Dataset table above. The genome FASTA files are not included. They can be downloaded from NCBI using the accession numbers listed above. The Excel workbook used in v2 is not included.

## Main findings

### v1: AMR-associated genes (RGI)

- In total, 563 RGI hits (Perfect and Strict) were reported across the ten genomes. These collapse to 76 unique gene names.
- The number of unique genes per genome ranged from 50 to 65 (Figure 1). EC04 (65) and EC06 (64) had the most; EC05 and EC09 (50 each) had the fewest.
- 46 of the 76 genes were detected in all ten genomes. 30 genes were detected in some genomes but not in others (Figure 2).
- 11 genes were detected in only one genome, for example MCR-1.1 and sul3 in EC04, aadA2 in EC06, tet(C) in EC08 and qacJ in EC07.
- TEM-1 and tet(A) were detected in EC03, EC04 and EC06 only.

These are database matches, not confirmed resistance. The genomes were not tested in the laboratory, and a gene that was not detected may still be present, because detection depends on the assembly, the database and the settings.

### v2: plasmids per genome

- MOB-recon reconstructed 26 plasmids in total (1,488,269 bp combined) in nine of the ten genomes. EC10 (K-12 MG1655) had no plasmid contig.
- The number of plasmids per genome ranged from 0 to 6 (Figure 4). EC08 had the most (6), followed by EC01 (5), then EC05 and EC06 (4 each).
- Predicted mobility: 9 conjugative, 14 mobilizable and 3 non-mobilizable plasmids.
- In EC03, two plasmid contigs were grouped by MOB-suite into one plasmid (cluster AA279, 213,194 bp).

### v2: location of AMR-associated genes

- Of the 563 RGI hits (Perfect and Strict), 534 were on chromosomal contigs and 29 were on plasmid contigs.
- The 29 plasmid hits were on six plasmids in five genomes (EC01, EC03, EC04, EC06 and EC08). No hit was on a plasmid in EC02, EC05, EC07, EC09 or EC10.

| Genome | Plasmid contig | Cluster | Size (bp) | Replicon types | Predicted mobility | RGI hits |
|---|---|---|---|---|---|---|
| EC01 | NZ_CP101297.1 | AB595 | 6,222 | rep_cluster_2335, rep_cluster_2373 | mobilizable | 3 |
| EC03 | NZ_CP027600.1 | AA279 | 213,194 (two contigs) | IncK2/Z, IncQ1 (this contig) | conjugative | 6 |
| EC04 | NZ_CP024139.1 | AA372 | 64,765 | IncI2 | conjugative | 1 |
| EC04 | NZ_CP024140.1 | AA176 | 166,233 | IncFIB, IncFIC, rep_cluster_2244 | conjugative | 9 |
| EC06 | NC_010488.1 | AA175 | 130,440 | IncFIB, IncFIC, rep_cluster_2244 | conjugative | 9 |
| EC08 | NC_011419.1 | AA474 | 100,021 | IncI-gamma/K1 | conjugative | 1 |

- Genes on these plasmids: sul2, APH(3'')-Ib and APH(6)-Id (EC01, EC03, EC04, EC06); TEM-1, tet(A) and APH(3')-Ia (EC03, EC04, EC06); dfrA14 (EC04, EC06); MCR-1.1 (EC04); sul3 and AAC(3)-IId (EC04); catII from Escherichia coli K-12 and aadA2 (EC06); tet(C) (EC08).
- In v1, TEM-1, tet(A) and APH(3')-Ia were detected only in EC03, EC04 and EC06. In v2 all three were located on plasmids in those genomes.
- Five of the six plasmids with AMR-associated genes were predicted to be conjugative. The remaining one (EC01, 6,222 bp) was predicted to be mobilizable.

### v2: single-genome genes (RGI) and AMRFinderPlus

- RGI detected 11 genes in only one genome. Six were on plasmids (AAC(3)-IId, aadA2, catII, MCR-1.1, sul3 and tet(C)) and five on the chromosome (EC-8, ampC, parC, UhpT and qacJ).
- Ten of the 11 genes were matched in the AMRFinderPlus output, sometimes under a different name: catII as catA2; EC-8 and ampC as blaEC; parC as the two mutations parC_S80I and parC_E84G; UhpT as uhpT_E350Q.
- The exception was qacJ (EC07). The RGI hit has 37.86% identity to the reference. AMRFinderPlus reported no element at that position. AMRFinderPlus and RGI both reported emrE, an SMR-family efflux gene, at a different position about 2.8 Mb away.
- Because of these naming and grouping differences, a gene that is single-genome in the CARD/RGI output is not necessarily an isolate-specific acquisition.

### Figures

![Figure 1](figures/genes_per_isolate.png)

Figure 1. Number of unique AMR-associated genes detected per genome in ten E. coli assemblies (RGI, Perfect and Strict hits).

![Figure 2](figures/gene_presence_absence_heatmap.png)

Figure 2. Presence/absence of the 30 AMR-associated genes that were not detected in all ten genomes (RGI, Perfect and Strict hits). Blue = detected, white = not detected.

![Figure 3](figures/perfect_vs_strict.png)

Figure 3. Number of Perfect and Strict RGI hits per genome (RGI results from v1).

![Figure 4](figures/plasmids_per_genome.png)

Figure 4. Number of plasmids per genome by predicted mobility (MOB-recon 3.1.9).

## Limitations

- Only ten assemblies were analysed, chosen from NCBI search results rather than at random. They include reference and type strains (for example K-12 MG1655 and ATCC 11775) and isolates from different sources, so the results do not represent E. coli as a whole.
- Gene detection is not resistance. A database match does not show that a gene is expressed or that an isolate is resistant. No laboratory susceptibility data were used.
- "Not detected" means not reported by RGI with these settings. The gene may still be present but missed because of assembly gaps, database coverage or thresholds.
- Only one RGI tool and database version was used (RGI 6.0.5+galaxy2 with CARD card_4_0_1). Other tools or later database versions may give different results.
- Loose and nudged hits were not included in the RGI run, so weaker matches are not reported.
- Source metadata are incomplete. Missing values are marked "not reported", and no values were inferred.
- Some CARD model names refer to other species (for example Klebsiella pneumoniae KpnE). These are the names of the database models that matched, not the species of the genome.
- Plasmid mobility is a prediction by MOB-suite from the presence of relaxase and mating-pair formation genes. It does not show that a plasmid transfers.
- Several replicon types are listed by MOB-suite only as rep_cluster numbers, without an Inc group name.
- The chromosome or plasmid assignment is made per contig. It does not show the position of a gene relative to mobile genetic elements on the same plasmid. Mobile genetic elements other than plasmids were not analysed.
- AMRFinderPlus was compared only with the 11 single-genome RGI genes, not with all 563 RGI hits.
- Sequence types and phylogeny were not analysed.

## References

- Alcock BP, et al. CARD 2023: expanded curation, support for machine learning, and resistome prediction at the Comprehensive Antibiotic Resistance Database. Nucleic Acids Research. 2023;51(D1):D690-D699.
- Gurevich A, Saveliev V, Vyahhi N, Tesler G. QUAST: quality assessment tool for genome assemblies. Bioinformatics. 2013;29(8):1072-1075.
- The Galaxy Community. The Galaxy platform for accessible, reproducible, and collaborative data analyses: 2026 update. Nucleic Acids Research. 2026;54(W1):W105-W116. doi:10.1093/nar/gkag469.
- O'Leary NA, et al. Reference sequence (RefSeq) database at NCBI: current status, taxonomic expansion, and functional annotation. Nucleic Acids Research. 2016;44(D1):D733-D745.
- Hyatt D, et al. Prodigal: prokaryotic gene recognition and translation initiation site identification. BMC Bioinformatics. 2010;11:119.
- Buchfink B, Xie C, Huson DH. Fast and sensitive protein alignment using DIAMOND. Nature Methods. 2015;12:59-60.
- Robertson J, Nash JHE. MOB-suite: software tools for clustering, reconstruction and typing of plasmids from draft assemblies. Microbial Genomics. 2018;4(8):e000206.
- Robertson J, Bessonov K, Schonfeld J, Nash JHE. Universal whole-sequence-based plasmid typing and its utility to prediction of host range and pathogenicity. Microbial Genomics. 2020;6(10).
- Feldgarden M, et al. AMRFinderPlus and the Reference Gene Catalog facilitate examination of the genomic links among antimicrobial resistance, stress response, and virulence. Scientific Reports. 2021;11:12728.

## How to reproduce

### v1

1. Download the ten assemblies from NCBI using the accession numbers in the Dataset table (for example with NCBI Datasets, or from the NCBI Assembly pages). The genome files are not stored in this repository.
2. Upload the FASTA files to Galaxy (usegalaxy.org) as one collection.
3. Run QUAST (5.3.0+galaxy3) and RGI Main (6.0.5+galaxy2, CARD card_4_0_1) with the settings listed under "Tools and versions".
4. Import the RGI tabular tables into a spreadsheet. Keep Cut_Off, Best_Hit_ARO, Drug_Class, Resistance_Mechanism and AMR_Gene_Family, and add a Sample_ID column.
5. Combine the tables, list each unique gene once, and mark 1 or 0 for each genome to build the matrix (`amr_analysis/amr_gene_summary.csv`).
6. Draw the bar chart (genes per genome) and the heatmap of the genes that differ between genomes.

### v2

1. Run MOB-recon (3.1.9+galaxy0) and AMRFinderPlus (4.2.7+galaxy0) on usegalaxy.eu with the settings listed under "Tools and versions", using the same ten FASTA files.
2. Import `contig_report.txt`, `mobtyper_results.txt` and the AMRFinderPlus tables into a spreadsheet, keeping all columns unchanged and adding a Sample_ID column where needed.
3. For each RGI hit, make the key Sample_ID + "_" + contig ID and look it up in the MOB_Contigs table to get the chromosome or plasmid status (`plasmid_analysis/tables/amr_location.csv`).
4. Count plasmids per genome by predicted mobility in the MOB_Plasmids table (`plasmid_analysis/tables/plasmid_summary.csv`) and draw the stacked column chart.

Results may change if a different tool version or a newer CARD release is used.
