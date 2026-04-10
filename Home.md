# Overview
## Goal
This project investigates how the Enterococcus faecium E745 isolated from vancomycin-resistant clinical survives and proliferates in human blood. I will use a combination of complete genome sequencing, transcriptome profiling (RNA-seq), and high-throughput transposon insertion sequencing (Tn-seq) in order to identify genes and metabolic pathways essential for growth in human serum.
## Type of sample and data
| DATA | Tissue | Stage | Tool |
| ----- | ----- | ----- | ---- |
| WGS | *Enterococcus faecium* E745 culture | - | Illumina HiSeq, PacBio RS II, Oxford Nanopore MinION |
| RNA-seq | *Enterococcus faecium* E745 culture (grown in BHI and human serum) | Mid-exponential phase | Illumina HiSeq 2500 |
| Tn-seq | *Enterococcus faecium* E745 transposon mutant library (grown in BHI and human serum) | - | Illumina HiSeq 2500 |

# Analysis/Software
| Analysis | Software | Type |
|----------|----------|------|
| Reads Quality Control | FastQC | Illumina |
| Reads preprocessing | Trimmomatic | Illumina |
| DNA assembly | Spades | Illumina |
| RNA assembly | Trinity | Illumina RNA |
| Assembly evaluation | MUMmerplot | Genome Sequence |
| Genome Comparison | BLAST | Nucleotide sequences |
| RNA mapping | BWA | Bacterial RNA |
| Annotation | Prokka | Bacteria |
| Differential Expression Analysis | Htseq, DESeq2，featureCounts | RNA |
| Visualization | IGV | Genome |
| SNP calling | BCFtools | SAM |

# Time Frame
| Days | Hours | Process | Status | Data Type | Software | Estimated Time |
|------|-------|---------|--------|-----------|----------|----------------|
| 27/3 | 2 | Seminar | Complete | - | - | 2h |
| 08/4 | 4 | Workshop | Complete | - | - | 4h |
| 10/4 | 4 | Project Plan | Complete | - | - | 4h |
| 13/4 | 4 | Reads Quality Control | Incomplete | Illumina | FastQC | 4h |
| 14/4 | 1 | Preprocessing | Incomplete | Illumina | Trimmomatic | 1h |
| 15/4 | 8 | Genome Assembly | Incomplete | Illumina | Spades, Trinity | 8h |
| 16/4 | 4 | Checkpoint of Genome Assembly | Incomplete | - | - | 4h |
| 21/4 | 1 | Genome Evaluation | Incomplete | Fasta | MUMmerplot | 5min |
| 22/04 | 1 | Genome Comparison | Incomplete | BLAST | Nucleotides Sequences | 1min |
| 24/04 | 1 | Annotation | Incomplete | RNA | Prokka | 5min |
| 28/4 | 4 | Checkpoint of Annotation | Incomplete | - | - | 4h |
| 5/5 | 1 | RNA Mapping | Incomplete | Bacterial RNA | BWA | 1h |
| 11/5 | 4 | Checkpoint of RNA Mapping | Incomplete | - | - | 4h |
| 13/5 | 12 | Read counting | Incomplete | BAM | featureCounts | 12h |
| 14/5 | 4 | SNP calling | Incomplete | SAM | BCFtools | 4h |
| 15/5 | 7 | DE analysis | Incomplete | Htseq, DESeq2 | RNA | 7h |
| 17/5 | 1 | Visualization | Incomplete | IGV | Genome | 1h |
| 19/5 | 4 | Checkpoint of DE analysis | Incomplete | - | - | 4h |
| 22/5 | 5 | Wiki | Incomplete | - | - | 5h |
| 26/5 | 7 | Project Presentation | Incomplete | - | - | 7h |

# Data Management Plan
<img width="2000" height="1000" alt="image" src="https://github.com/user-attachments/assets/df6020b1-614a-450c-90cb-f891127758d3" />
