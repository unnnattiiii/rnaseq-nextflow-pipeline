# RNA-seq Analysis Pipeline (Nextflow DSL2)

A modular RNA-seq pipeline built with Nextflow DSL2. It takes paired-end FASTQ
files and produces QC reports, trimmed reads, splice-aware alignments (BAM) and
a gene-level count table. Each tool runs in its own container.

> **Status.** The pipeline runs end to end on one test sample (SRR6357070), and
> all six processes completed. The test result is **not biologically
> meaningful**: 0% of reads aligned to the dm6 reference, so 0 reads were
> counted. The reason is a mismatch between the reads and the reference, not a
> code failure. See [Known issues](#known-issues) and [docs/METHODS.md](docs/METHODS.md).

Full background (RNA-seq biology, dUTP stranded libraries, what featureCounts
counts), the pipeline architecture, a step-by-step account of the work, and the
verified results are in **[docs/METHODS.md](docs/METHODS.md)**.

## Pipeline overview

```
samplesheet.csv
      |
      +--> FASTQC_RAW ---------------------------------------------+
      |                                                            |
      +--> FASTP --+--> FASTQC_TRIMMED ----------------------------+--> MULTIQC
                   |                                               |
                   +--> HISAT2 --> samtools sort/index --> FEATURECOUNTS
                                                  (BAM)     (counts)
```

## Steps

1. **FastQC** on raw reads (`FASTQC_RAW`)
2. **fastp**: adapter trimming and quality filtering (`FASTP`)
3. **FastQC** on trimmed reads (`FASTQC_TRIMMED`)
4. **HISAT2**: splice-aware alignment to the reference genome, then `samtools sort` and `samtools index` (`HISAT2`)
5. **featureCounts**: gene-level read counting against a GTF annotation (`FEATURECOUNTS`)
6. **MultiQC**: aggregated QC report (`MULTIQC`)

FastQC appears twice on purpose: once before trimming, to see the raw data, and
once after, to check that trimming worked.

## Repository layout

| Path | Purpose |
|------|---------|
| `main.nf` | Workflow: channels, process wiring, parameter defaults |
| `modules/*.nf` | One file per tool: `fastqc.nf`, `fastp.nf`, `hisat2.nf`, `featurecounts.nf`, `multiqc.nf` |
| `nextflow.config` | Executor, container engine (Singularity, SLURM), resources, parameter values |
| `run_pipeline.sh` | SLURM wrapper that runs `nextflow run main.nf -resume` on the cluster |
| `samplesheet.csv` | Sample sheet: `sample,fastq_1,fastq_2` (see Known issues) |
| `genome/dm6/` | HISAT2 index for *Drosophila melanogaster* dm6, plus `make_dm6.sh` (index incomplete, see Known issues) |
| `data/` | Input FASTQ (git-ignored) |
| `results/` | Published outputs (git-ignored) |
| `docs/METHODS.md` | Methods, provenance and verified results |

## Requirements

- **Nextflow**: version 25.10.4 was used for the recorded runs. The earlier
  `>= 21.10` in this README was not tested.
- **Java**: required by Nextflow (the recorded runs used OpenJDK 21).
- **Container engine**, one of:
  - **Docker** (used for the recorded local runs; on Apple Silicon the runs use
    `--platform linux/amd64`, which `nextflow.config` set at one point).
  - **Singularity/Apptainer** (the current `nextflow.config`, for HPC).
- **SLURM** for the cluster wrapper, or run locally with the default executor.
- **Genome index and annotation** for your reference (see Usage). They are not
  in the repository.

Tools run inside BioContainers images, so FastQC, fastp, HISAT2, samtools,
Subread (featureCounts) and MultiQC do not need to be installed.

## Usage

### 1. Clone and create the folders

```bash
git clone <this repository> rnaseq-nextflow-pipeline
cd rnaseq-nextflow-pipeline
mkdir -p data logs
```

`logs/` must exist before `run_pipeline.sh` is submitted, because its SLURM
output path points there.

### 2. Build or place the reference

For HISAT2, the index prefix is a directory plus the name `genome`, so that
`<dir>/genome.1.ht2` ... `<dir>/genome.8.ht2` exist. `genome/dm6/make_dm6.sh` shows
how the dm6 index was built (it downloads from UCSC, so review it before running).
You also need a GTF annotation for the same reference.

### 3. Write the sample sheet

One row per sample, with absolute or project-relative paths:

```csv
sample,fastq_1,fastq_2
SRR6357070,data/SRR6357070_1.fastq.gz,data/SRR6357070_2.fastq.gz
```

Paired-end only. The committed `samplesheet.csv` lists files that are not in the
repository and will fail (see Known issues).

### 4. Run

Set the reference on the command line, which overrides `nextflow.config`:

```bash
nextflow run main.nf \
  --input samplesheet.csv \
  --outdir results \
  --genome_index /path/to/index_dir \
  --gtf /path/to/annotation.gtf \
  -resume
```

On the cluster (SLURM, Singularity), submit the wrapper:

```bash
sbatch run_pipeline.sh
```

Local Docker runs need a config change, because the committed `nextflow.config`
enables Singularity and not Docker. The Docker settings used for the recorded
runs are listed in [docs/METHODS.md, section 2.4](docs/METHODS.md#24-container-and-executor-settings).

## Output

Everything is published under `--outdir` (default `results`).

| Directory | Contents |
|-----------|----------|
| `fastqc_raw/` | FastQC HTML and ZIP reports for raw reads |
| `fastp/` | Trimmed FASTQ (`*.trimmed.fastq.gz`), fastp JSON and HTML |
| `fastqc_trimmed/` | FastQC HTML and ZIP reports for trimmed reads |
| `hisat2/` | Coordinate-sorted BAM and BAI |
| `featurecounts/` | Count table (`*_counts.txt`) and assignment summary (`*.summary`) |
| `multiqc/` | `multiqc_report.html` and `multiqc_data/` |

`results/fastqc/` is left over from an earlier single-FASTQC version of the
pipeline (April 20). It is not used by the current modules.

## Results (test sample SRR6357070, dm6 reference)

Numbers from the files in `results/` (full sources in
[docs/METHODS.md, section 4](docs/METHODS.md#4-results-verified-numbers)).

**Read processing (fastp).** 50,000 read pairs in, 47,606 pairs out (95.2%
retained). Low-quality reads removed 4,656; 132 reads failed the N limit; 8,878
reads had adapters trimmed. Q30 rose from 90.98% to 93.68%.

**QC (FastQC).** Raw reads are 101 bp, 40% GC, Sanger/Illumina 1.9 encoding. The
"per base sequence content" and "sequence duplication levels" modules fail on
raw and trimmed reads. FastQC reports 31.6% and 33.2% unique sequence for raw
R1 and R2.

**Alignment (HISAT2).** 47,606 pairs aligned to dm6, **0.00% overall alignment
rate**.

**Counting (featureCounts).** **0 of 47,606** alignments assigned. The count
table has 17,807 gene rows, all zero.

**MultiQC.** The report includes fastp and trimmed FastQC data only. Raw FastQC
is dropped because of a sample-name collision (see Known issues).

## Test data

The pipeline was run locally with the SRR6357070 test pair (50,000 read pairs,
101 bp, Illumina) against the dm6 reference, as a plumbing test.

The reads' FASTQ headers carry `kraken:taxid|4932` on every read. NCBI assigns
taxid 4932 to *Saccharomyces cerevisiae*. The previous README described these as
human reads; the project does not contain the SRA metadata to settle this. The
reads do not align to dm6 under either description.

## Known issues

These are inconsistencies found while documenting the project. They are listed
here, not fixed in the code.

1. **Three references disagree.** `main.nf` defaults to `genome/grch38` (and a GRCh38
   GTF). `nextflow.config` points to `genome/yeast` and `genome/yeast.gtf`. The
   only index present is `genome/dm6`, and the recorded results used dm6. None of
   the three is complete in the project.
2. **Results came from an older config.** The recorded results used commit
   `939308f`: Docker, dm6 index and GTF (the `.command.sh` files and BAM header
   confirm this). The current working tree (commit `6a7ac78`) is Singularity, SLURM
   and yeast.
3. **Docker vs. Singularity.** The README originally said "All tools run inside
   Docker containers". The modules are BioContainers images, and the current
   config uses Singularity. Both are documented above.
4. **Stranding is not set.** `featurecounts.nf` does not pass `-s` (featureCounts
   defaults to unstranded, `-s 0`). `hisat2.nf` does not pass `--rna-strandness`.
   For a dUTP stranded library these should be `-s 2` and `--rna-strandness RF`.
   `featurecounts.nf` passes `-p` (paired-end), which is correct for these data.
5. **Reference index is incomplete.** `genome/dm6/` has `genome.2` through `.8`
   `.ht2` but not `.1` or `.5`. HISAT2 needs all eight.
6. **Annotation is missing.** `genome/dm6.gtf` is not in the project, so the
   featureCounts work directory has a broken symlink.
7. **Sample sheet does not match the data.** `samplesheet.csv` lists
   `CTRL_1`, `CTRL_2`, `PD_1`, `PD_2`. Those files are not in `data/`. The
   run used sample `SRR6357070`.
8. **Module versions have drifted.** The results used fastp 0.20.1 and HISAT2
   `--threads 2`. The module files now pin fastp 0.23.2 and `--threads 4`.
9. **MultiQC omits raw FastQC.** Raw and trimmed FastQC zips share the sample
   name `SRR6357070_1` after MultiQC strips `.trimmed`, so raw data is skipped.
10. **Test data appear to be yeast, not human.** See Test data above.

## Limitations and next steps

- No biological result yet. A test with a matching reference (human GRCh38 or
  yeast) and its annotation is needed.
- Add stranding parameters (`--strandness`) and set them for the library
  preparation.
- Give raw and trimmed FastQC distinct sample names so MultiQC includes both.
- Pin each module to one container version and record it in the outputs.
- Add a Docker profile next to the Singularity/SLURM profile.
- Add an output check (non-zero counts, alignment rate above a threshold).
- Add a differential expression step (for example DESeq2) on the count matrix.
- Add `stub:` blocks to the modules so `nextflow run main.nf -stub` can check the wiring without containers.

## Author

Unnati Moradiya
