---
marp: true
title: nf-core/ampliseq Clinic
---

# nf-core/ampliseq Clinic

Get your own paired-end Illumina amplicon data running through nf-core/ampliseq

**Today's approach:** the docs are the tool. This deck just points you at them.

---

## Bookmark these three

1. **Pipeline page** — https://nf-co.re/ampliseq
   Introduction / Usage / Parameters / Output / Results tabs
2. **General nf-core docs** — https://nf-co.re/docs
   Anything true for *all* nf-core pipelines
3. **Institutional profiles** — https://nf-co.re/configs
   `-profile uppmax`, `-profile naiss`, etc.

---

## Step 1 — Know what ampliseq needs

Open **ampliseq → Usage**: https://nf-co.re/ampliseq/docs/usage

- Samplesheet format
- `--primer_fwd` / `--primer_rev`
- Optional `--metadata`

Check **Parameters**: https://nf-co.re/ampliseq/parameters
— the authoritative flag list, generated from the pipeline schema

**Exercise:** write your command *before* you touch a terminal

---

## Example samplesheet (paired-end, two runs)

`samplesheet.csv` (comma-separated; `.tsv` and `.yml` also accepted):

```
sample,fastq_1,fastq_2,run
sample1,./reads/S1_R1_001.fastq.gz,./reads/S1_R2_001.fastq.gz,run1
sample2,./reads/S2_R1_001.fastq.gz,./reads/S2_R2_001.fastq.gz,run1
sample3,./reads/S3_R1_001.fastq.gz,./reads/S3_R2_001.fastq.gz,run2
sample4,./reads/S4_R1_001.fastq.gz,./reads/S4_R2_001.fastq.gz,run2
```

- `sample` + `fastq_1` required; `fastq_2` required for paired-end
- IDs: unique, start with a letter
- FastQ must be `.gz`
- `run` only needed for multi-run data

Official example: github.com/nf-core/ampliseq → `docs/usage.md`

---

## No data of your own? Use the test data

Four paired-end 16S (V4) samples from `-profile test`, about 300 KB per file.
Download commands: participant guide, "No data of your own?"

- Primers: `GTGYCAGCMGCCGCGGTAA` / `GGACTACNVGGGTWTCTAAT`
- Build the samplesheet yourself: one row per sample, `_R1_` and `_R2_` files

---

## Step 2 — nf-core basics (applies to any pipeline)

https://nf-co.re/docs/usage/introduction

- `-profile` → software + where jobs run
- `--flag` → pipeline parameter
- `-flag` → Nextflow option
- Pin a version: `-r <version>`
- Resume a crashed run: `-resume`

```
nextflow run nf-core/ampliseq \
  -r <version> -profile <docker/uppmax/naiss/...> \
  --input "samplesheet.csv" \
  --primer_fwd <p1> --primer_rev <p2> \
  --outdir "./results"
```

---

## Step 3 — Pick your track

| Track | Profile | Docs |
|---|---|---|
| Laptop | `docker` / `singularity` / `conda` | nf-co.re/docs/get_started/environment_setup |
| UPPMAX Pelle (UU + workshop accounts) | `uppmax` + `--project` | nf-co.re/configs/uppmax |
| Arrhenius (NAISS) | `naiss` + `--project <id>-cpu` | nf-co.re/configs/naiss |
| PacBio + Seqera *(rare)* | Seqera launch form | docs.seqera.io/platform |

Pelle and Arrhenius: ampliseq 3.x needs Nextflow 26.04.0 or newer. If the module is older, install your own. On Arrhenius, run from `/nobackup/proj/disk/`, not `/home`.

Always test first: `-profile test,<yours>`

---

## Keep long HPC runs alive

Runs can take hours. Losing your connection would normally kill the process.

`screen`/`tmux` aren't just "multiplexers" — the key feature is **detach, walk away, reattach later** to the same still-running session.

- **`screen`**: `screen -S ampliseq` → detach `Ctrl-a d` → reattach `screen -r ampliseq`
- **`tmux`**: `tmux new -s ampliseq` → detach `Ctrl-b d` → reattach `tmux attach -t ampliseq`

New to `screen`? Quick guide: opensource.com/article/21/4/gnu-screen-cheat-sheet

UPPMAX and Arrhenius: run Nextflow on the login node inside the session. Arrhenius has several login nodes: note `hostname` so you can reattach on the same one.

---

## Step 4 — When it breaks

1. **Troubleshooting docs** — nf-co.re/docs/usage/troubleshooting
2. **Exit code** (137 = OOM, 140 = timeout)
3. **GitHub issues** — github.com/nf-core/ampliseq/issues
4. **Slack** — `#ampliseq`, `#helpdesk-hpc-sweden`

---

## By the end of today, you should be able to find...

- [ ] Samplesheet format
- [ ] Full parameter list
- [ ] Right `-profile` for your machine
- [ ] How to pin a version
- [ ] Where to start when a run fails
- [ ] Where outputs land (Output tab)

**That's the win — not just a finished run.**
