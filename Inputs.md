# Defaults
```
input            = null
outdir           = 'results'
length_threshold = 1.2
read_limit       = 1000000
```

# Descriptions
## `--input`
Path to a samplesheet in the following format:
- sample01: paired-end Illumina reads example
- sample02: single-end Illumina reads example
- sample03: Oxford Nanopore reads example
```csv
sample,assembly,truth,fastq_1,fastq_2,fastq_l
sample01,sample01.fa.gz,truth01.fa.gz,sample01_R1.fastq.gz,sample01_R2.fastq.gz,
sample02,sample02.fa.gz,truth02.fa.gz,sample01_R1.fastq.gz,,
sample02,sample02.fa.gz,truth02.fa.gz,,,sample03.fastq.gz
```
- sample: sample name
- assembly: file path to the assembly being tested
- truth: file path to the truth sequence being compared to
- fastq_1: file path to the forward Illumina reads used to create the test assembly (can be the only read provided)
- fastq_2: file path to the reverse Illumina reads used to create the test assembly (must be supplied with a forward read)
- fastq_l: file path to the long reads used to create the test assembly (cannot be supplied with fastq_1 and/or fastq_2)
> [!NOTE]
> Nextflow requires absolute file paths in samplesheets
