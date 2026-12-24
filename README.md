# Comparative analysis of antimicrobial resistance-associated genes in Escherichia coli genomes

**Author:** Ayush Gupta | BSc Student (IGNOU)

**Project Type:** Independent Bioinformatics Project (December 2026)

https://orcid.org/0009-0008-4310-7410
https://doi.org/10.5281/zenodo.25104760

## Summary

This project screens ten publicly available Escherichia coli genome assemblies from NCBI for known antimicrobial resistance (AMR)-associated genes. Assembly quality was summarised with QUAST, and genes were identified with RGI (Resistance Gene Identifier) using the CARD database, run on Galaxy. The detected genes were compared across the ten genomes in a presence/absence matrix.

This is a computational analysis of public data. A gene detected in a genome is not proof that the isolate is resistant to an antibiotic, and no laboratory susceptibility testing was done.

## Research question

Which known antimicrobial resistance-associated genes are detected in a selected set of ten E. coli genome assemblies, and how do the detected gene profiles differ between isolates?

## Objectives

- Select ten E. coli genome assemblies from NCBI and record their accessions and metadata.
- Assess assembly statistics with QUAST.
- Screen the assemblies for AMR-associated genes with RGI and the CARD database.
- Build a gene-by-genome presence/absence matrix.
- Visualise the results in a bar chart and a heatmap.

## Dataset

Ten Escherichia coli genome assemblies were selected from NCBI. The search was filtered to organism Escherichia coli, assembly level Complete, and annotated genomes. RefSeq records (accessions starting GCF_), which are NCBI's curated versions of the assemblies, were used for all ten. Ten assemblies were chosen from the filtered results; this was not a random sample. Isolates were not selected by resistance phenotype, and no susceptibility data were used. The set includes reference strains and strains from different sources, so it does not represent E. coli as a whole.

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

## Workflow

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

## Repository structure

- `data/genome_metadata.csv`: genome accessions and NCBI metadata
- `data/ncbi_metadata/`: original NCBI metadata files
- `amr_analysis/raw_tool_outputs/`: untouched RGI tabular and JSON outputs from Galaxy
- `amr_analysis/amr_gene_summary.csv`: gene-by-genome presence/absence matrix
- `amr_analysis/all_amr_hits.csv`: all RGI hits for the ten genomes
- `quality_control/`: QUAST reports and `assembly_quality.csv`
- `figures/`: Figure 1 (genes per genome) and Figure 2 (heatmap)
- `report/final_report.pdf`: full written report with embedded figures

The genome FASTA files are not included. They can be downloaded from NCBI using the accession numbers listed above.

## Main findings

- In total, 563 RGI hits (Perfect and Strict) were reported across the ten genomes. These collapse to 76 unique gene names.
- The number of unique genes per genome ranged from 50 to 65 (Figure 1). EC04 (65) and EC06 (64) had the most; EC05 and EC09 (50 each) had the fewest.
- 46 of the 76 genes were detected in all ten genomes. 30 genes were detected in some genomes but not in others (Figure 2).
- 11 genes were detected in only one genome, for example MCR-1.1 and sul3 in EC04, aadA2 in EC06, tet(C) in EC08 and qacJ in EC07.
- TEM-1 and tet(A) were detected in EC03, EC04 and EC06 only.

These are database matches, not confirmed resistance. The genomes were not tested in the laboratory, and a gene that was not detected may still be present, because detection depends on the assembly, the database and the settings.

### Figures

![Figure 1](figures/genes_per_isolate.png)

Figure 1. Number of unique AMR-associated genes detected per genome in ten E. coli assemblies (RGI, Perfect and Strict hits).

![Figure 2](figures/gene_presence_absence_heatmap.png)

Figure 2. Presence/absence of the 30 AMR-associated genes that were not detected in all ten genomes (RGI, Perfect and Strict hits). Blue = detected, white = not detected.

## Limitations

- Only ten assemblies were analysed, chosen from NCBI search results rather than at random. They include reference and type strains (for example K-12 MG1655 and ATCC 11775) and isolates from different sources, so the results do not represent E. coli as a whole.
- Gene detection is not resistance. A database match does not show that a gene is expressed or that an isolate is resistant. No laboratory susceptibility data were used.
- "Not detected" means not reported by RGI with these settings. The gene may still be present but missed because of assembly gaps, database coverage or thresholds.
- Only one tool and database version was used (RGI 6.0.5+galaxy2 with CARD card_4_0_1). Other tools or later database versions may give different results.
- Loose and nudged hits were not included in the RGI run, so weaker matches are not reported.
- Source metadata are incomplete. Missing values are marked "not reported", and no values were inferred.
- Some CARD model names refer to other species (for example Klebsiella pneumoniae KpnE). These are the names of the database models that matched, not the species of the genome.
- Plasmids, mobile genetic elements and sequence types were not analysed.

## References

- Alcock BP, et al. CARD 2023: expanded curation, support for machine learning, and resistome prediction at the Comprehensive Antibiotic Resistance Database. Nucleic Acids Research. 2023;51(D1):D690-D699.
- Gurevich A, Saveliev V, Vyahhi N, Tesler G. QUAST: quality assessment tool for genome assemblies. Bioinformatics. 2013;29(8):1072-1075.
- The Galaxy Community. The Galaxy platform for accessible, reproducible, and collaborative data analyses: 2026 update. Nucleic Acids Research. 2026;54(W1):W105-W116. doi:10.1093/nar/gkag469.
- O'Leary NA, et al. Reference sequence (RefSeq) database at NCBI: current status, taxonomic expansion, and functional annotation. Nucleic Acids Research. 2016;44(D1):D733-D745.
- Hyatt D, et al. Prodigal: prokaryotic gene recognition and translation initiation site identification. BMC Bioinformatics. 2010;11:119.
- Buchfink B, Xie C, Huson DH. Fast and sensitive protein alignment using DIAMOND. Nature Methods. 2015;12:59-60.
- Chen Q, et al. Whole-genome sequencing and antimicrobial resistance analysis of multidrug-resistant Escherichia coli isolates revealing conserved efflux pump systems. Antibiotics / PMC12785056. 2026.
- Kirkwood M, Vohra P, Bawn M, Thilliez G, Pye H, Tanner J, et al. Ecological niche adaptation of Salmonella Typhimurium U288 is associated with altered pathogenicity and reduced zoonotic potential (and comparative commensal E. coli WGS AMR surveillance). Frontiers in Veterinary Science / PMC6918588 (PMID: 31847943). 2019.
- Genomic insights of antibiotic-resistant Escherichia coli isolates harboring tet(A), sul3, and mobile genetic elements. Microorganisms / PMC12108210 (PMID: 40426513). 2025.
- Genomic insights of mcr-1 harboring Escherichia coli by geographical region and One Health reservoir. Frontiers in Microbiology / PMC9884825 (PMID: 36726572). 2023.
- Phenotype–genotype discordance in antimicrobial resistance profiles of Gram-negative clinical isolates. Journal of Antimicrobial Chemotherapy / PMC12596052 (PMID: 40985147). 2025.

## How to reproduce

1. Download the ten assemblies from NCBI using the accession numbers in the Dataset table (for example with NCBI Datasets, or from the NCBI Assembly pages). The genome files are not stored in this repository.
2. Upload the FASTA files to Galaxy (usegalaxy.org) as one collection.
3. Run QUAST (5.3.0+galaxy3) and RGI Main (6.0.5+galaxy2, CARD card_4_0_1) with the settings listed under "Tools and versions".
4. Import the RGI tabular tables into a spreadsheet. Keep Cut_Off, Best_Hit_ARO, Drug_Class, Resistance_Mechanism and AMR_Gene_Family, and add a Sample_ID column.
5. Combine the tables, list each unique gene once, and mark 1 or 0 for each genome to build the matrix (`amr_analysis/amr_gene_summary.csv`).
6. Draw the bar chart (genes per genome) and the heatmap of the genes that differ between genomes.
7. Compile the written findings and figures into the final report (report/final_report.pdf).

Results may change if a different tool version or a newer CARD release is used.
