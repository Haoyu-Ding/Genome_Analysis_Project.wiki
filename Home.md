# Overview
## Goal
This project investigates how the Enterococcus faecium E745 isolated from vancomycin-resistant clinical survives and proliferates in human blood. I will use a combination of complete genome sequencing, transcriptome profiling (RNA-seq), and high-throughput transposon insertion sequencing (Tn-seq) to identify genes and metabolic pathways essential for growth in human serum.
## Type of sample and data
| DATA | Tissue | Stage | Tool |
| ----- | ----- | ----- | ---- |
| WGS | *Enterococcus faecium* E745 culture | - | Illumina HiSeq, PacBio RS II, Oxford Nanopore MinION |
| RNA-seq | *Enterococcus faecium* E745 culture (grown in BHI and human serum) | Mid-exponential phase | Illumina HiSeq 2500 |
| Tn-seq | *Enterococcus faecium* E745 transposon mutant library (grown in BHI and human serum) | - | Illumina HiSeq 2500 |

# Analysis/Software
| Analysis | Software | Type |
|----------|----------|------|
| Reads Quality Control | FastQC | RNA |
| Reads preprocessing | Trimmomatic | RNA |
| DNA assembly | Canu | PacBio |
| Assembly evaluation | QUAST | Fasta |
| Genome Comparison | MummerPlot | Fasta |
| RNA mapping | BWA | DNA&Bacterial RNA |
| Annotation | Prokka | Fasta |
| Differential Expression Analysis | Htseq, DESeq2，featureCounts | RNA |
| Visualization | IGV | Genome, BAM |
| SNP calling | BCFtools | SAM |

# Time Frame
| Days | Hours | Process | Status | Data Type | Software | Estimated Time |
|------|-------|---------|--------|-----------|----------|----------------|
| 27/3 | 2 | Seminar | Complete | - | - | 2h |
| 08/4 | 4 | Workshop | Complete | - | - | 4h |
| 10/4 | 4 | Project Plan | Complete | - | - | 4h |
| 15/4 | 8 | Genome Assembly | Complete | PacBio | Canu | 8h |
| 16/4 | 4 | Mandatory Lab Genome Assembly | Incomplete | - | - | 4h |
| 21/4 | 1 | Genome Evaluation | Incomplete | Fasta | QUAST | 5min |
| 23/4 | 1 | Genome Comparison | Incomplete | Fasta | MummerPlot | 1min |
| 24/4 | 1 | Annotation | Incomplete | Fasta | Prokka | 5min |
| 28/4 | 4 | Mandatory Lab Annotation | Incomplete | - | - | 4h |
| 1/5 | 1 | Reads Quality Control | Incomplete | RNA | FastQC | 1h |
| 2/5 | 1 | Preprocessing | Incomplete | RNA | Trimmomatic | 1h |
| 3/5 | 1 | Reads Quality Control | Incomplete | RNA | FastQC | 1h |
| 5/5 | 1 | RNA Mapping | Incomplete | DNA&Bacterial RNA | BWA | 1h |
| 11/5 | 4 | Mandatory Lab RNA Mapping | Incomplete | - | - | 4h |
| 13/5 | 12 | Read counting | Incomplete | BAM | featureCounts | 12h |
| 14/5 | 4 | SNP calling | Incomplete | SAM | BCFtools | 4h |
| 15/5 | 7 | DE analysis | Incomplete | RNA | Htseq, DESeq2 | 7h |
| 17/5 | 1 | Visualization | Incomplete | Genome&BAM | IGV | 1h |
| 19/5 | 4 | Mandatory Lab DE analysis | Incomplete | - | - | 4h |
| 22/5 | 5 | Wiki | Incomplete | - | - | 5h |
| 26/5 | 7 | Project Presentation | Incomplete | - | - | 7h |

# Data Management Plan
<img width="2000" height="1000" alt="image" src="https://github.com/user-attachments/assets/df6020b1-614a-450c-90cb-f891127758d3" />

# Organization Plan
<img width="412" height="700" alt="截屏2026-04-21 02 21 46" src="https://github.com/user-attachments/assets/ca221ad8-fa10-4923-8eb9-87c27c3e9cb9" />

