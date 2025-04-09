# Comprehensive 16S rRNA Sequencing Analysis Using Mothur on Negishi

## Introduction
This tutorial will guide you through the analysis of 16S rRNA gene sequencing data using [Mothur](https://mothur.org/), a powerful open-source tool for microbial community analysis. We will assume that you are working on Purdue's Negishi cluster and using `ml biocontainers` and `ml mothur` to access the software.

This guide follows best practices for analyzing **MiSeq** amplicon sequencing data, covering:
- Quality control and preprocessing
- OTU clustering and taxonomic classification
- Data analysis and visualization

> **Note:** New to command-line bioinformatics? Check out the [Linux & Command Line Basics](https://github.com/Diet-Microbiome-Interactions-Lab/Bioinformatics-Guidelines/wiki/Chapter-2:-The-Command-Line) before diving in!

---

If you are working with large datasets, you will need to submit jobs using **SLURM** (more details below).

---

## Setting Up Your Working Directory

Before running Mothur, organize your files properly:
```bash
mkdir -p /scratch/negishi/$USER/16S_analysis
cd /scratch/negishi/$USER/16S_analysis
```
Copy your raw sequencing files (FASTQ) to this directory.

---

## Step 2: Preparing Mothur for MiSeq Analysis
Mothur provides a **MiSeq SOP (Standard Operating Procedure)** that is widely accepted for 16S data. We will follow a structured approach.


# Mothur Batch Script for 16S Analysis

## Why We Use Mothur for 16S Analysis

Mothur is one of the most widely used software tools for processing and analyzing 16S rRNA gene sequencing data, particularly for microbial ecology studies. It allows for the cleaning, processing, and analysis of raw sequence data from platforms like Illumina MiSeq. In this tutorial, we will go through a **batch script** approach, explaining **why each command** is used and how they contribute to the overall analysis pipeline.

### Step 1: Setting Up Your Environment

Before you start, you'll need to load Mothur through the **module** system on Negishi:

```bash
ml biocontainers
ml mothur
```

Confirm Mothur is loaded by running:
```bash
mothur -v
```
You should see the version number printed.

**Why this is necessary:**
- **`ml biocontainers`**: This command loads the environment for containerized software, providing an easy way to access pre-configured tools for bioinformatics without worrying about dependencies.
- **`ml mothur`**: This loads Mothur from Purdue's environment, ensuring that you're using the latest stable version without needing to install it manually.

### Step 2: Creating the Batch File

A Mothur batch script is a file containing a sequence of Mothur commands. These commands are executed in order, and the results are saved to output files. The batch script allows you to automate and repeat the analysis, ensuring consistency across your datasets.

**Example batch file (`batch_script.txt`):**

```bash
# 1. Set working directory
set.dir(input="/path/to/your/data", output="/path/to/output/")

# 2. Trim sequences to remove barcodes and primers
trim.seqs(fasta=your_sequences.fasta, 
          oligos=your_oligos.oligos, 
          maxambig=0, 
          maxhomop=8, 
          minlength=200, 
          maxlength=300)

# 3. Filter sequences to remove short and low-quality sequences
screen.seqs(fasta=your_sequences.trim.fasta, 
            group=your_groups.groups, 
            maxambig=0, 
            maxhomop=8, 
            minlength=200)

# 4. Align the sequences against the reference database
align.seqs(fasta=your_sequences.trim.screen.fasta, 
           reference=silva.v4.align)

# 5. Remove unwanted sequences (chimera removal, etc.)
remove.seqs(fasta=your_sequences.trim.screen.align.fasta, 
            accnos=chimera.accnos)

# 6. Create a distance matrix for OTU clustering
dist.seqs(fasta=your_sequences.trim.screen.align.fasta, 
          output=your_dist_matrix.dist)

# 7. Cluster sequences into OTUs at 97% identity
cluster(threshold=0.03, 
        dist=your_dist_matrix.dist)

# 8. Classify the OTU
classify.seqs(fasta=your_sequences.trim.screen.align.fasta, 
              taxonomy=silva.v4.tax, 
              method=bayes)
```

---

### Explanation of Each Step

#### Step 1: Setting the Working Directory

```bash
set.dir(input="/path/to/your/data", output="/path/to/output/")
```

- **What it does**: This sets the input and output directories for your analysis. Mothur will look for the sequence data in the input directory and store the results in the output directory.
- **Why it's necessary**: Setting the directory is essential for Mothur to know where to look for files and where to save results. This helps keep your analysis organized.

#### Step 2: Trimming Sequences

```bash
trim.seqs(fasta=your_sequences.fasta, 
          oligos=your_oligos.oligos, 
          maxambig=0, 
          maxhomop=8, 
          minlength=200, 
          maxlength=300)
```

- **What it does**: This step trims your sequences by removing barcodes and primers, ensuring that only the region of interest (the 16S gene) remains. It also enforces quality control by setting the maximum number of ambiguous bases (`maxambig`), the maximum number of consecutive identical bases (`maxhomop`), and the minimum and maximum lengths for the sequences (`minlength` and `maxlength`).
- **Why it's necessary**: Raw sequence data often contains primers and barcodes that need to be removed for accurate analysis. By trimming the sequences, you're focusing only on the relevant region of the 16S gene, ensuring quality control.

#### Step 3: Filtering Sequences

```bash
screen.seqs(fasta=your_sequences.trim.fasta, 
            group=your_groups.groups, 
            maxambig=0, 
            maxhomop=8, 
            minlength=200)
```

- **What it does**: This command screens the sequences for low-quality data. It uses the trimmed sequence file and the group file to filter sequences based on quality criteria (such as ambiguous bases and homopolymers).
- **Why it's necessary**: Screening sequences ensures that you're working with high-quality data. This is a crucial step before moving to downstream analyses like alignment and clustering.

#### Step 4: Aligning Sequences

```bash
align.seqs(fasta=your_sequences.trim.screen.fasta, 
           reference=silva.v4.align)
```

- **What it does**: This step aligns the sequences against a reference database, such as the Silva 16S rRNA database, to identify the closest matches.
- **Why it's necessary**: Aligning sequences is essential to determine the correct position of each sequence in the 16S rRNA gene. This helps to identify differences and similarities between the sequences, which is crucial for clustering and taxonomy classification.

#### Step 5: Removing Unwanted Sequences

```bash
remove.seqs(fasta=your_sequences.trim.screen.align.fasta, 
            accnos=chimera.accnos)
```

- **What it does**: This removes sequences that are flagged as chimeras or other unwanted sequences. Chimera sequences can arise during PCR amplification and need to be removed to avoid skewing the analysis.
- **Why it's necessary**: Chimera removal ensures the accuracy of your OTU (Operational Taxonomic Unit) clustering. False sequences introduced during amplification could distort results.

#### Step 6: Creating a Distance Matrix

```bash
dist.seqs(fasta=your_sequences.trim.screen.align.fasta, 
          output=your_dist_matrix.dist)
```

- **What it does**: This command calculates a distance matrix, which quantifies the genetic distance between each pair of sequences.
- **Why it's necessary**: A distance matrix is used for clustering sequences based on their genetic similarity. Sequences that are very similar are grouped together in OTUs.

#### Step 7: Clustering Sequences into OTUs

```bash
cluster(threshold=0.03, 
        dist=your_dist_matrix.dist)
```

- **What it does**: This clusters the sequences into OTUs based on a threshold (in this case, 3% difference, or 97% similarity).
- **Why it's necessary**: OTU clustering is a key step in microbiome analysis, where sequences that are more than 97% similar are considered to belong to the same OTU. This step helps group sequences that likely represent the same organism.

#### Step 8: Classifying the OTUs

```bash
classify.seqs(fasta=your_sequences.trim.screen.align.fasta, 
              taxonomy=silva.v4.tax, 
              method=bayes)
```

- **What it does**: This classifies each OTU against a reference taxonomy, like the Silva 16S taxonomy database, using Bayesian classification.
- **Why it's necessary**: Taxonomy classification helps identify the microorganisms represented by each OTU. This is important for understanding the biodiversity in your samples.

---

### Final Notes

- **Make sure to replace placeholders** (like `your_sequences.fasta`, `your_oligos.oligos`, etc.) with your actual file names and paths.
- **Ensure your input files are properly formatted**: Mothur requires sequences in `.fasta` format and other files (like group and taxonomy files) to be correctly structured.
- **Check Mothur documentation** regularly for updates on commands and options, as it is actively developed.

By following this batch script and understanding the theory behind each step, you’ll be able to confidently process 16S sequencing data and derive meaningful results for your microbiome studies.

### Create a Mothur Batch Script
Instead of typing each command manually, create a Mothur batch file (e.g., `mothur_script.batch`) that contains:
```bash
make.file(inputdir=., type=gz)   # Creates a file list from raw FASTQ files
screen.seqs(fasta=stability.trim.contigs.fasta, group=stability.contigs.groups, maxambig=0, maxlength=275)
unique.seqs(fasta=stability.trim.contigs.fasta)
align.seqs(fasta=stability.trim.contigs.unique.fasta, reference=silva.v4.fasta)
screen.seqs(fasta=stability.trim.contigs.unique.align, start=13862, end=23444, maxhomop=8)
filter.seqs(fasta=stability.trim.contigs.unique.good.align, vertical=T, trump=.)
pre.cluster(fasta=stability.trim.contigs.unique.good.filter.fasta, diffs=2)
chimera.vsearch(fasta=stability.trim.contigs.unique.good.filter.precluster.fasta, dereplicate=T)
remove.seqs(fasta=stability.trim.contigs.unique.good.filter.precluster.fasta, accnos=stability.trim.contigs.unique.good.filter.precluster.denovo.vsearch.accnos)
classify.seqs(fasta=stability.trim.contigs.unique.good.filter.precluster.pick.fasta, reference=trainset16_022016.pds.fasta, taxonomy=trainset16_022016.pds.tax, cutoff=80)
```
Save and exit (`CTRL + X`, then `Y` to save).

Run the script in Mothur:
```bash
mothur mothur_script.batch
```
---

## Step 3: Cluster OTUs and Assign Taxonomy
OTU clustering helps define microbial diversity in your samples.
```bash
cluster.split(fasta=stability.trim.contigs.unique.good.filter.precluster.pick.fasta, count=stability.trim.contigs.unique.good.filter.precluster.count_table, taxonomy=stability.trim.contigs.unique.good.filter.precluster.pick.tax, splitmethod=classify, taxlevel=4, cutoff=0.03)
make.shared(list=stability.trim.contigs.unique.good.filter.precluster.pick.opti_mcc.list, count=stability.trim.contigs.unique.good.filter.precluster.count_table, label=0.03)
classify.otu(list=stability.trim.contigs.unique.good.filter.precluster.pick.opti_mcc.list, count=stability.trim.contigs.unique.good.filter.precluster.count_table, taxonomy=stability.trim.contigs.unique.good.filter.precluster.pick.tax, label=0.03)
```
This step assigns sequences to taxonomic groups based on a 97% similarity threshold (OTU definition).

---

## Step 4: Analyzing Alpha and Beta Diversity
### Alpha Diversity (Within-Sample Diversity)
```bash
summary.single(shared=stability.trim.contigs.unique.good.filter.precluster.pick.opti_mcc.shared, calc=nseqs-sobs-chao-shannon, subsample=10000)
```
This calculates richness and diversity metrics like **Shannon Index**.

### Beta Diversity (Between-Sample Diversity)
```bash
dist.shared(shared=stability.trim.contigs.unique.good.filter.precluster.pick.opti_mcc.shared, calc=braycurtis)
``` 
Use these distance matrices for PCoA or NMDS visualizations in R.

---

## Step 5: Visualizing Results
While Mothur can generate some plots, many users export data to **R** for visualization.

#### Example: Importing into R
```r
library(phyloseq)
shared <- import_mothur_shared("stability.trim.contigs.unique.good.filter.precluster.pick.opti_mcc.shared")
tax <- import_mothur_taxonomy("stability.trim.contigs.unique.good.filter.precluster.pick.tax")
physeq <- merge_phyloseq(shared, tax)
plot_richness(physeq, x="Sample", measures=c("Shannon", "Chao1"))
```

---

## Common Pitfalls & Troubleshooting
- **Problem: Mothur crashes or runs out of memory.**
  - **Solution:** Use SLURM job submission (`sbatch` scripts) and request sufficient resources.
- **Problem: Unexpectedly few OTUs.**
  - **Solution:** Check filtering parameters; too stringent filtering may remove valid sequences.
- **Problem: SILVA alignment fails.**
  - **Solution:** Ensure reference file is correctly formatted and matches your region.
- **Problem: SLURM job fails due to exceeding memory.**
  - **Solution:** Increase memory request (`--mem=32G` in `sbatch` script).

---

## Submitting a Job to SLURM on Negishi
For large datasets, **do not run interactively**. Instead, create an `mothur.slurm` file:
```bash
#!/bin/bash
#SBATCH --job-name=mothur_analysis
#SBATCH --nodes=1
#SBATCH --ntasks=16
#SBATCH --time=24:00:00
#SBATCH --mem=64G
#SBATCH --output=mothur_output.log

ml biocontainers
ml mothur

mothur mothur_script.batch
```
Submit the job:
```bash
sbatch mothur.slurm
```
Monitor with:
```bash
squeue -u $USER
```
---

## Conclusion
This tutorial covered essential 16S analysis steps using Mothur on Purdue's Negishi cluster. By following these best practices, you ensure reproducible and high-quality microbiome research.

For further details, consult the [official Mothur MiSeq SOP](https://mothur.org/wiki/MiSeq_SOP/). Happy sequencing!
