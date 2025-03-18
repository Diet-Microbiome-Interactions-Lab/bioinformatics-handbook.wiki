# So you got your sequencing data, what's next?
Great, you received your sequencing data! If you're in the Diet-Microbiome Interactions (DMIL) lab, the location is probably here: `/depot/gcore/web/users/lindems`. This is where the [Purdue Genomics Core](https://www.purdue.edu/discoverypark/bioinformatics/resources/genomics-core.php) automatically places the data once you receive it from them. In this folder, you should see your data in a folder most likely prefixed what an *hr* and then 5 numbers, followed by your project name. For example, `hr03588_DanesProject`.  
In this folder, you will see multiple nested child folders for each sequencing sample, along with many .html and .json files that give you metadata about the sequencing.  
Inside a sample folder, such as `/depot/gcore/web/users/lindems/hr03588_DanesProject/077823_Sample1/`, you'll see the following folders:  
```
077823_Sample1/
├── Unaligned/
├── Unaligned_filtered/
└── Unaligned_filtered_unpaired/
```
*Note: this may be different depending on the type of sequencing (Paired-End vs. Single-End)*
* Unaligned: Contains the raw sequencing data as output directly from the sequencer.
* Unaligned_filtered: Contains sequencing reads that have undergone initial quality filtering and adapter trimming.
* Unaligned_filtered_unpaired: Contains reads that were originally part of a pair (in Unaligned_filtered) but one of the reads in the pair was discarded during quality filtering.

Most often you'll choose the **Unaligned_filtered** samples, but use the Bindley's reference guides to make the best decision for which samples to use. It is possible that quality filtering or adapter trimming for these samples are not to your liking, which may make you want to use the Unaligned samples. It's important to note here all the fastq files in these folders stem from the same origin off the sequencer, they are just different spots in the trimming and adapting pipeline.

# Quality Control
**Key question to ask yourself**: Are my sequences good enough to move on with the analysis?  
Before starting any analysis, it is **critical** to ensure you both understand the source of your data and that it is high enough quality to provide meaningful results. I've had several projects where people sent me data without any context and asked me to process and analyze it. There have been times where the processing/analysis was not necessary due to bad experimental design or samples, and other times where the sequencing data off the sequencer was so bad there was hardly any reason to analyze it. One thing us computational biologists cannot do, is take data that comes to us from a bad experimental design or machine malfunction and magically make it better. Yes, there are ways to take bad data, prune the worst parts, and make it "not as bad data", but sometimes it takes wisdom to know you're starting from too bad of a spot. With that, let's move on!  

## Programs we will use
* FastQC
* Trimmomatic

There are several programs to use to determine the quality of your sequencing reads, but [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) is our go-to favorite. It's simple: takes in 1 or more fastq files, and spits out an HTML report, which you're able to view in your favorite browser (GoogleChrome, Safari, whatever), and make decisions about next steps. Here are the basic parts to performing fastqc:
* Load in the program: `ml biocontainers fastqc` *Note: I do recommend using some sort of \<VIRTUAL ENVIRONMENT\> instead*
* Call the executable: `fastqc`
* Specify the proper parameters: ``

### Follow-along example
1. Find the data in `/depot/lindems/data/Chapter-X-Metagenomics/raw_data/` and **copy** it into your scratch space into a folder called `/scratch/negishi/\<USERNAME\>/Chapter-X-Metagenomics/raw_data`. Navigate to this scratch directory.  
```
$ mkdir -p /scratch/negishi/ddeemer/Chapter-X-Metagenomics/raw_data
$ cp /depot/lindems/data/Chapter-X-Metagenomics/raw_data/*.fastq /scratch/negishi/ddeemer/Chapter-X-Metagenomics/raw_data/
$ cd /scratch/negishi/ddeemer/Chapter-X-Metagenomics/raw_data/
```

2. Create a base SLURM submission script
```
#!/bin/bash
#SBATCH -A lindems
#SBATCH --nodes=1
#SBATCH --ntasks=64
#SBATCH --mem=64G
#SBATCH --time=24:00:00
```
3. Load in the biocontainers and fastqc modules in the SLURM file
```
ml biocontainers fastqc
```
4. Call the fastqc program with appropriate parameters
```
fastqc raw_data/*.fastq.gz -o fastqc_results -t 64
```
*Pro tip*: The --ntasks in the SLURM script specifies threads for the job, and the -t parameter in (4) the calling of fastqc tells the program how many threads to specify. Each thread processes a fastq file, so if you had 8 fastq files to process and specify 4 threads, the program will start by simultaneous, or in parallel, processing 4 fastq files. Once each is done, each thread will move on to the next file. To use simplified math, if it takes each thread to process a fastq file in 5 minutes, if you had 8 total files and used 4 threads, in theory the job would complete in 10 minutes. If you specify 8 threads, all 8 files will be processed at once and take a total of 5 minutes to finish. If you specify any more than 8 threads while having 8 files, it won't speed up the process at all. TL/DR: use the same number of threads as you have fastq files, so in our example, change these params to --ntasks=2 and -t 2!

5. The final slurm script!
```
#!/bin/bash
#SBATCH -A lindems
#SBATCH --nodes=1
#SBATCH --ntasks=64
#SBATCH --mem=64G
#SBATCH --time=24:00:00

ml biocontainers fastqc
fastqc raw_data/*.fastq.gz -o fastqc_results -t 64
```

## Understanding FastQC results
TBD

# Assembly
Pass

# Read Mapping
Pass

# Binning
Pass

# Manual Curation of Bins
Once you have metagenomic bins, or metagenome-assemble genomes (MAGs), you want to check the quality of these before you move on. In order to check the quality, you need to understand what fundamental questions you are trying to understand before you can do anything else. Further, you must intimately know what a MAG is and the purpose of creating them in the first place.

MAGs are imperfect model representations of real biological organisms and genome fragments within a biomass sample containing 1 or many organisms. There are 2 main ways we can check the quality of a MAG
1. Align each MAG to a database of known organisms to assign a taxonomy and reference genome. Here, we can see how close our MAG is to a known organism, which also allows us to determine how 'complete' or 'contaminated' the MAG is.
2. Use non-reference based metrics to determine how well the MAG resolved. For example, if we are dealing with a bacterial chromosome, perfection would be 1 single contig for the whole MAG that is circular (i.e., the start and the end can be ligated to make a complete chromosome).

## Kraken Classification
Purpose: To classify small reads/contigs against a known database of organism DNA fragments.
How to use: 

```bash
ml biocontainers
ml kraken2
```


# Gene Calling
Pass

# Comparative Genomics
Pass