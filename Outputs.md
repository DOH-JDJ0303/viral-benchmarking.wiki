All outputs will be saved to the path specified by `--outdir` (default: `results/`).

## Benchmarking Results Summary (`metrics.csv`)
Assembly and read-level benchmarking results are summarized into a single, comma-separated file located at `${outdir}/metrics.csv`. Column descriptions are provided below:
| Column | Description | Source |
|-|-|-|
| sample | Sample name. | `input samplesheet` |
| ncErrors | Nextclade errors (if they occured). | `nextclade` |
| sampleLength | Sample assembly length (bp). | `custom script` |
| truthLength | Truth assembly length (bp). | `custom script` |
| substitutions | Number of nucleotide substitutions in the sample assembly, compared to the truth assembly. | `nextclade` |
| deletions | Number of nucleotide deletions in the sample assembly, compared to the truth assembly. | `nextclade` |
| insertions | Number of nucleotide insertions in the sample assembly, compared to the truth assembly. Does not include `fauxInsertions`. | `nextclade` |
| fauxInsertions | Number of insertions resulting from `N` characters in the sample. These result when the reference genome contains regions absent in the sample. These are ignored when calculating accuracy. | `nextclade` |
| missing | Number of nucleotides in the truth assembly that are missing in the sample assembly. This includes nucleotides reported in the `totalMissing` column of the Nextclade results (`N`) and the nucleotides missing on the termini (`-`). | `nextclade` |
| terminiMissing | Number of nucleotides located on the termini of the truth assembly that are missing in the sample assembly. This is reported separately by Nextclade. | `nextclade` |
| nonACGTNs | Number of nucleotides in the sample that are not `A`, `T`, `C`, `G`, or `N`. | `nextclade` |
| aligned | Number of nucleotides in the truth assembly that aligned to the sample assembly (`truthLength - missing`). | `custom script` |
| disagreements | Number of aligned nucleotides that did not agree (`substitutions + deletions + insertions + nonACGTNs`). | `custom script` |
| completeness | Percent of nucleotides in the truth assembly that aligned to the sample assembly (`100 * aligned / truthLength`). | `custom script` |
| accuracy | Percent of aligned nucleotides in the sample assembly that matched the truth assembly (`100 * [aligned - disagreements] / aligned`). | `custom script` |
| nReads | Total number of reads (paired-end reads: `fastq_1 * 2`). | `custom script` |
| perReadsMapped | Percent of the total reads mapped to the truth assembly. | `samtools coverage` + `custom script` |
| readCov | Percent of the truth assembly covered by at least one read. | `samtools coverage` |
| meanReadDepth | Average read depth across the truth assembly. | `samtools coverage` |
| meanReadQual | Average read quality (Phred) score. | `samtools coverage` |
| meanMapQual | Average read mapping quality score with the truth assembly. | `samtools coverage` |
