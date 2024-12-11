All outputs will be saved to the path specified by `--outdir` (default: `results/`).

## Benchmarking Results Summary (`metrics.csv`)
Assembly and read-level benchmarking results are summarized into a single, comma-separated file located at `${outdir}/metrics.csv`. A description of the column values is provided below:
| Column | Description | Source |
|-|-|-|
| sample | Sample name. | `input samplesheet` |
| nc_errors | Nextclade errors (if they occured). | `nextclade` |
| slen | Sample assembly length (bp). | `custom script` |
| tlen | Truth assembly length (bp). | `custom script` |
| sub | Number of nucleotide substitutions in the sample assembly, compared to the truth assembly. | `nextclade` |
| del | Number of nucleotide deletions in the sample assembly, compared to the truth assembly. | `nextclade` |
| ins | Number of nucleotide insertions in the sample assembly, compared to the truth assembly. | `nextclade` |
| miss | Number of missing nucleotides in the sample assembly located in the internal regions of the truth assembly (`N`). | `nextclade` |
| other | Number of nucleotides in the sample that are not `A`, `T`, `C`, `G`, or `N`. | `nextclade` |
| term | Number of missing nucleotides in the sample assembly located in the terminal regions of the truth assembly. | `nextclade` |
| completeness | Percent of nucleotides in the truth assembly that aligned to the sample assembly. | `custom script` |
| accuracy | Percent of aligned nucleotides in the sample assembly that matched the truth assembly. | `custom script` |
| n_reads | Total number of reads (paired-end reads: `fastq_1 *2`). | `custom script` |
| per_reads_mapped | Percent of the total reads mapped to the truth assembly. | `samtools coverage` + `custom script` |
| read_cov | Percent of the truth assembly covered by at least one read. | `samtools coverage` |
| mean_read_depth | Average read depth across the truth assembly. | `samtools coverage` |
| mean_read_q | Average read quality (Phred) score. | `samtools coverage` |
| mean_map_q | Average read mapping quality score with the truth assembly. | `samtools coverage` |
