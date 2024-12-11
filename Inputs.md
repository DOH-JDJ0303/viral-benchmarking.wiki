# Defaults
```
input            = null
outdir           = 'results'
length_threshold = 1.2
read_limit       = 1000000
```

# Descriptions
## `--input`
Path to a comma-separated samplesheet containing the `sample name`, `sample assembly`, `truth assembly`, and one or more `fastq file` (optional). 
> [!NOTE]
> Nextflow requires absolute file paths in samplesheets
See the example below:
- **sample01:** sample with paired-end Illumina reads
- **sample02:** sample with single-end Illumina reads
- **sample03:** sample with Oxford Nanopore reads
- **sample04:** sample with no reads provided

```csv
sample,assembly,truth,fastq_1,fastq_2,fastq_l
sample01,sample01.fa.gz,truth01.fa.gz,sample01_R1.fastq.gz,sample01_R2.fastq.gz,
sample02,sample02.fa.gz,truth02.fa.gz,sample01_R1.fastq.gz,,
sample03,sample03.fa.gz,truth03.fa.gz,,,sample03.fastq.gz
sample04,sample04.fa.gz,truth04.fa.gz,,,,
```
> [!NOTE]
> The read columns (`fastq_1`, `fastq_2`, and `fastq_l`) are optional and may be excluded from the samplesheet.

Samplesheet column descriptions:
```
sample:   sample name
assembly: file path to the sample assembly
truth:    file path to the 'truth' assembly
fastq_1:  file path to the forward Illumina reads used to create the sample assembly (optional; can be the only read provided; cannot be supplied with `fastq_l`)
fastq_2:  file path to the reverse Illumina reads used to create the sample assembly (optional; must be supplied with `fastq_1`; cannot be supplied with `fastq_l`)
fastq_l:  file path to the long reads used to create the sample assembly (optional; cannot be supplied with `fastq_1` and/or `fastq_2`)
```

## `--outdir`
Path to the output directory where results will be saved.

## `--length_threshold`
How much longer the sample assembly can be than the truth assembly (as a proportion of the truth assembly length) before the tool will attempt to extract the truth region from the sample assembly using Minimap2 and BedTools. This value must be >= 1. 
> [!WARNING]
> Nextclade will fail to align the sample assembly if it is much larger than the truth assembly.

## `--read_limit`
The maximum number of reads in the supplied FASTQ file(s) to include when calculating read-level metrics. FASTQ files exceeding this threshold will be randomly subsampled to the read limit with `seqtk subseq`. The combined read count is considered for paired-end reads (i.e., fastq_1 read count * 2). Metrics are adjusted to reflect the approximate values obtained using the full read set (see example below):
```
 estimated full read metric = subsampled read metric * ( full read count / subsampled read count )
``` 