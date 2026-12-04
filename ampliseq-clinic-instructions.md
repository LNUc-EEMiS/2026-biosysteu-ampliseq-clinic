# nf-core/ampliseq Clinic — Participant Guide

**Goal of today:** get your own paired-end Illumina amplicon data running through nf-core/ampliseq, using the *official documentation* as your main tool — not this sheet.
This guide is a map to the docs, not a replacement for them.
Whenever there's a link, open it and look for the answer there first.

---

## 0. Before you touch anything: bookmark these three pages

1. **nf-core/ampliseq pipeline page** — https://nf-co.re/ampliseq
   Every nf-core pipeline has a page like this with tabs: *Introduction, Usage, Parameters, Output, Results*.
   This is your home base for the whole day.
2. **nf-core general docs** — https://nf-co.re/docs
   Covers everything that's true for *all* nf-core pipelines (installation, running, profiles, troubleshooting).
   If a question isn't ampliseq-specific, it's answered here.
3. **nf-core/configs institutional profiles** — https://nf-co.re/configs
   The list of `-profile` names for specific HPCs/institutes, including `uppmax` and `naiss` (Arrhenius).

---

## 1. Find out what nf-core/ampliseq actually needs from you

Before running anything, open the **ampliseq → Usage** tab (https://nf-co.re/ampliseq/docs/usage) and answer these for yourself:

- What does my **samplesheet** need to look like?
  (Look for the "Samplesheet input" section.)
- Do I have my **primer sequences** (`--primer_fwd` / `--primer_rev`)?
  If you genuinely have no primers in your reads, note the `--skip_cutadapt` option — but only use it if you're sure.
- Do I want to attach **metadata** (`--metadata`)?
  Optional, but improves downstream plots.

Then check the **Parameters** tab (https://nf-co.re/ampliseq/parameters) — this is auto-generated from the pipeline schema and is the authoritative list of every flag.
Searching this page is faster than searching old blog posts or forum threads.

**Exercise for participants:** before running the pipeline, write down the exact command you *think* you'll need, using only what you found on these two pages.

### Example samplesheet, for reference

The pipeline ships its own example samplesheet — worth opening once so you've seen a real one: https://github.com/nf-core/ampliseq/blob/master/docs/usage.md (see "Samplesheet input").

Here's a minimal one for our clinic's case (paired-end Illumina, two sequencing runs), assuming your fastq files live in a `reads/` subdirectory of your working directory (see the tip on organizing your working directory below).
This block shows **what the file contains** — it is not a command, so don't paste it into the terminal (you'll get `sample: command not found`).
Section 4, Track B shows how to create such a file from the terminal.

```
sample,fastq_1,fastq_2,run
sample1,./reads/S1_R1_001.fastq.gz,./reads/S1_R2_001.fastq.gz,run1
sample2,./reads/S2_R1_001.fastq.gz,./reads/S2_R2_001.fastq.gz,run1
sample3,./reads/S3_R1_001.fastq.gz,./reads/S3_R2_001.fastq.gz,run2
sample4,./reads/S4_R1_001.fastq.gz,./reads/S4_R2_001.fastq.gz,run2
```

A few rules straight from the schema (confirm against the Usage tab, these can change between versions):

- Comma-separated (`.csv`, as above), tab-separated (`.tsv`) and YAML (`.yml`/`.yaml`) are all accepted.
  This guide uses `.csv`: tabs often turn into spaces when copy-pasted, which breaks a `.tsv`.
- `sample` and `fastq_1` are **required**; `fastq_2` and `run` are optional (`fastq_2` is required for paired-end data, which is our case).
- `sample` must be unique, start with a letter, and contain only letters, numbers, or underscores.
- FastQ files must be gzip-compressed (`.fastq.gz` / `.fq.gz`).
- Only fill in `run` if your samples came from more than one sequencing run — it lets the pipeline model each run's error profile separately.
- Relative paths like `./reads/...` are read from the folder you start `nextflow run` in, not from where the samplesheet is saved.

**Exercise:** build your own samplesheet for your actual files using this as a template, then check it against the Usage tab's rules before you launch anything.

### No data of your own? Use the pipeline's test data

The small dataset behind `-profile test` works as practice data: four samples of paired-end Illumina 16S rRNA reads (V4 region), all from one sequencing run, about 300 KB per file.
Once you've set up your working folder with its `reads/` subdirectory (Section 3) on the machine you'll run on (Section 4), download the eight files into `reads/`:

```bash
cd reads
wget https://raw.githubusercontent.com/nf-core/test-datasets/ampliseq/testdata/1a_S103_L001_R1_001.fastq.gz
wget https://raw.githubusercontent.com/nf-core/test-datasets/ampliseq/testdata/1a_S103_L001_R2_001.fastq.gz
wget https://raw.githubusercontent.com/nf-core/test-datasets/ampliseq/testdata/1_S103_L001_R1_001.fastq.gz
wget https://raw.githubusercontent.com/nf-core/test-datasets/ampliseq/testdata/1_S103_L001_R2_001.fastq.gz
wget https://raw.githubusercontent.com/nf-core/test-datasets/ampliseq/testdata/2a_S115_L001_R1_001.fastq.gz
wget https://raw.githubusercontent.com/nf-core/test-datasets/ampliseq/testdata/2a_S115_L001_R2_001.fastq.gz
wget https://raw.githubusercontent.com/nf-core/test-datasets/ampliseq/testdata/2_S115_L001_R1_001.fastq.gz
wget https://raw.githubusercontent.com/nf-core/test-datasets/ampliseq/testdata/2_S115_L001_R2_001.fastq.gz
cd ..
```

No `wget` on your laptop (e.g. on macOS)? Replace `wget` with `curl -LO` on each line.

The primers for this data are `GTGYCAGCMGCCGCGGTAA` (forward) and `GGACTACNVGGGTWTCTAAT` (reverse).
Now build a samplesheet for the eight files: each sample has an `_R1_` and an `_R2_` file, and you choose the sample names yourself.
Then run the pipeline as for your own data.

**Tip — easiest way to actually build this file:** for most people, the simplest approach is to fill it in as a spreadsheet in Excel (or Google Sheets/Numbers) on your own laptop, save/export it as `.csv`, then transfer that one small file over to your working directory alongside your data.
Open the exported file in a text editor once to check it really uses commas: Excel with Swedish settings writes semicolons (`;`) instead.
If you need to make a small edit once it's already on the cluster or your laptop's terminal — fixing a typo, adding a row — the simplest text editor to do that with is `nano`: run `nano samplesheet.csv`, edit directly, then save and exit with `Ctrl-O` (write out) followed by `Ctrl-X` (exit).
No need to learn `vim` or `emacs` for this.

**Tip — save time if you don't need the QIIME2 plots:** the downstream QIIME2-based steps (barplots, diversity analysis, differential abundance testing) are often the slowest part of a run.
If you're mainly after ASVs/taxonomy and don't need those plots, add `--skip_qiime` to skip them — worth deciding on up front, especially if compute time is tight during the clinic.
Check the Parameters tab for the exact scope of what this skips versus related flags like `--skip_taxonomy`.

---

## 2. Everyone: get the basics of running any nf-core pipeline

Read (or skim) the **"Run your first pipeline"** guide: https://nf-co.re/docs/usage/introduction and https://nf-co.re/docs/get_started/run-your-first-pipeline

Key ideas you should be able to explain afterward:

- Nextflow pulls the pipeline code and containers automatically — you don't clone a repo by hand.
- `-profile` (single dash) picks *how software is provided and where jobs run* (docker, singularity, conda, or an institutional profile like `uppmax`).
- `--` (double dash) flags are pipeline parameters (`--input`, `--outdir`, `--primer_fwd`, etc.); `-` (single dash) flags are Nextflow options (`-profile`, `-resume`, `-r`).
- Always pin a pipeline version with `-r <version>` (e.g. `-r 3.1.0`) for reproducibility — check the current stable release on the ampliseq page.
  Without `-r`, you get the pipeline's default branch, possibly an old cached copy, and your run is not reproducible.
- `-resume` lets you re-launch after a crash without redoing finished steps.

**Tip — installing your own Nextflow:** if a cluster's preloaded Nextflow module is older than what ampliseq requires (ampliseq 3.x needs Nextflow 26.04.0 or newer; the `manifest` in the pipeline's `nextflow.config` states the minimum), you don't need admin help — Nextflow installs into your own home directory with one command.
See the official install docs: https://nf-co.re/docs/get_started/environment_setup/nextflow (or https://www.nextflow.io/docs/latest/install.html).
This is often the fastest fix when `nextflow -v` on a cluster is behind what the pipeline expects.
This is also exactly what you'll do if you're on **Track A (your own laptop)** — there's no cluster module to load, so a self-install is the normal, expected route rather than a workaround.

A minimal shape (fill in the blanks yourself from what you read in Section 1):

```bash
nextflow run nf-core/ampliseq \
  -r <version> \
  -profile <docker/singularity/uppmax/naiss/...> \
  --input "samplesheet.csv" \
  --primer_fwd <your primer> \
  --primer_rev <your primer> \
  --outdir "./results"
```

Don't just copy this — go confirm each part against the docs pages above.

---

## 3. New to the terminal? The minimum you need for today

If you've never really used a command-line terminal before, this is genuinely the whole toolkit you need for Tracks A–C below — not a full Linux course, just the handful of moves that come up in this guide.

Everything for today happens from a terminal prompt: on your laptop that means opening a terminal app; on UPPMAX or Arrhenius it's what you land in right after logging in over SSH.
From there, four commands cover almost everything:

- `pwd` — prints where you currently are.
  Run this whenever you're unsure of your location; it's harmless and always safe to run.
- `ls` — lists what's in your current directory.
  Add `-lh` (`ls -lh`) for a fuller listing with human-readable file sizes — useful for checking how big your fastq files are before a transfer.
- `cd <name>` — moves into a directory named `<name>`.
  `cd ..` moves up one level; typing `cd` alone (no argument) takes you back to your home directory.
- `mkdir <name>` — creates a new, empty directory named `<name>`.

Put together, this is the pattern you'll use before running anything today — make a working folder, move into it, and confirm where you are:

```bash
mkdir ampliseq_clinic
cd ampliseq_clinic
pwd
ls
```

The `pwd` output here gives you the **full path** to this folder — worth noting down, since you'll want it later when writing paths into your samplesheet or pointing `--outdir` somewhere specific.
`ls` will show nothing yet, until you add or transfer files into it.

**Worth setting up now: a `reads` subdirectory.** Inside this working folder, make one more directory to keep your sequence files separate from everything else:

```bash
mkdir reads
```

Your fastq files (transferred in, or copied locally on a laptop) should end up inside this `reads/` folder.
This isn't strictly required by ampliseq, but it keeps your working directory tidy, and it's exactly the layout the example samplesheet above assumes (`./reads/S1_R1_001.fastq.gz`, etc.) — so the paths you write into your samplesheet will line up directly with where your files actually are.

One habit worth having from the start: press **Tab** while typing a filename or path to auto-complete it.
This avoids retyping long fastq filenames by hand, and sidesteps the typos that samplesheet validation will otherwise catch you on later.

---

## 4. Choose your track: where will you run it?

**One thing worth stating clearly up front, since it's commonly misunderstood: on both HPC tracks below, you never write or submit a Slurm job script yourself.** Nextflow does that for you. The `uppmax` and `naiss` profiles tell Nextflow how to talk to Slurm on each cluster — so when you type `nextflow run ...` (inside `screen` or `tmux`, as described in each track), Nextflow itself submits each pipeline step as its own Slurm job behind the scenes, waits for results, and moves on. You are not expected to know `sbatch`, write a batch script, or manage the queue by hand — that's precisely the point of the institutional profile.

### Track A — Your own laptop

- Docs: https://nf-co.re/docs/usage/introduction and https://nf-co.re/docs/get_started/environment_setup/overview
- You'll need Nextflow + one of Docker / Singularity / Conda installed.
  The Environment Setup docs walk through installing each.
- Use `-profile docker` (or `singularity`/`conda` depending what you installed).
- Before doing anything else, open a terminal and set up a working folder for today using the `mkdir`/`cd` pattern from Section 3 above — this is where you'll keep your samplesheet, your data (or a shortcut to it), and your results.
- Even without a network transfer, it's worth putting your fastq files into a `reads/` subdirectory of that working folder (same convention as the other tracks) — either copy them there, or if they're large, a symbolic link (`ln -s /original/path/to/data reads`) avoids duplicating the files while still giving you the tidy `./reads/...` paths for your samplesheet.
- **Before running on your real data**, run the pipeline's built-in test profile first to confirm your setup works:
  ```bash
  nextflow run nf-core/ampliseq -r 3.1.0 -profile test,docker --outdir test_results
  ```
  This is the standard nf-core "does my install work" sanity check — always do this on a new machine.

### Track B — UPPMAX Pelle (Uppsala University users and workshop student accounts)

Docs: https://nf-co.re/configs/uppmax and UPPMAX's own pages https://docs.uppmax.uu.se/software/nextflow/ and https://docs.uppmax.uu.se/getting_started/login_pelle/

**1. Log in.**
Workshop participants get a student account and a course project id from the instructors.

```bash
ssh <username>@pelle.uppmax.uu.se
```

**2. Find your project id.**
On Pelle, project ids look like `uppmax2026-2-25`.
`projinfo` lists the projects you're a member of (`groups` or SUPR also work).

```bash
projinfo
```

**3. Make a working folder.**
Right after logging in, you'll land in your home directory — use `cd` to move into your project's directory (instructors will give you the path for the workshop; otherwise ask your PI or check SUPR), then make a working folder with a `reads/` subdirectory, same pattern as in Section 3:

```bash
cd <your project directory>
mkdir -p ampliseq_clinic/reads
cd ampliseq_clinic
```

**4. Start `screen` (or `tmux`).**
Run Nextflow on the **login node** inside `screen` or `tmux` (see Track C for how they work) — the nf-core `uppmax` profile docs recommend this.
Pelle has two login nodes behind `pelle.uppmax.uu.se`, so note the `hostname` output before you start the session; to reattach later, log in to that node directly (e.g. `ssh <username>@pelle1.uppmax.uu.se`).
For more on `screen`, see the [workshop guide](workshop-guide_ampliseq_on_arrhenius_uppmax_and_local_machine.md).

```bash
hostname
screen -S ampliseq
```

**5. Load Nextflow.**
ampliseq 3.x needs Nextflow 26.04.0 or newer.
`module avail Nextflow` lists the installed versions; on Pelle the default (26.04.6) is new enough, so a plain `module load Nextflow` works.

```bash
module load Nextflow
nextflow -version
```

If no listed version is new enough, install your own copy as in Track C below, loading a Java module (version 17 or newer, see `module avail Java`) instead of the Arrhenius one.
Apptainer (which runs the containers) is installed system-wide on Pelle, so there's no module to load for it.

**6. Download the pipeline.**
This downloads ampliseq 3.1.0, or updates an older copy you might already have.
It's saved automatically under `~/.nextflow/assets/`, no matter which folder you're in.

```bash
nextflow pull nf-core/ampliseq -r 3.1.0
nextflow info nf-core/ampliseq
```

`> 3.1.0 [t]` should appear in the list printed by `nextflow info` (near the bottom); `>` marks a downloaded version, `[t]` a released one.

**7. Get your data into `reads/`.**
Use `rsync` or `scp` from your own machine to copy files to the cluster (or the reverse, to fetch results back).
UPPMAX's transfer docs, with copy-pasteable examples: https://docs.uppmax.uu.se/cluster_guides/transfer_pelle/
If you're working with sensitive data on Bianca, transfers go through the separate Transit service instead — see https://docs.uppmax.uu.se/cluster_guides/transfer_bianca/.
Using the test data instead? Run the `wget` commands from Section 1 here on Pelle, inside your working folder — then no transfer is needed.
Either way, check what actually arrived before building your samplesheet:

```bash
ls reads
```

**8. Create the samplesheet.**
For the test data, this writes all four samples into `reads/samplesheet.csv`.
Run it from your working folder (`ampliseq_clinic`); for your own data, change the sample names and file names.

```bash
cat > reads/samplesheet.csv << 'EOF'
sample,fastq_1,fastq_2
S1,./reads/1_S103_L001_R1_001.fastq.gz,./reads/1_S103_L001_R2_001.fastq.gz
S1a,./reads/1a_S103_L001_R1_001.fastq.gz,./reads/1a_S103_L001_R2_001.fastq.gz
S2,./reads/2_S115_L001_R1_001.fastq.gz,./reads/2_S115_L001_R2_001.fastq.gz
S2a,./reads/2a_S115_L001_R1_001.fastq.gz,./reads/2a_S115_L001_R2_001.fastq.gz
EOF
cat reads/samplesheet.csv
```

**9. Run the pipeline.**
The general shape on Pelle:

```bash
nextflow run nf-core/ampliseq \
  -r <version> \
  -profile uppmax \
  --project <UPPMAX_PROJECT_ID> \
  --input <path to your samplesheet> \
  --primer_fwd <forward primer> \
  --primer_rev <reverse primer> \
  --outdir <results folder>
```

Try filling it out yourself with the information from above. Hints for filling it in:

- `-r`: the ampliseq version you pulled in step 6 (`3.1.0`).
- `--project`: your project id from step 2 (two dashes — it's a parameter used by the `uppmax` profile, not a Nextflow core flag).
- `--input`: the path to your samplesheet, seen from your working folder (`reads/samplesheet.csv`).
- `--primer_fwd` / `--primer_rev`: for the test data, `GTGYCAGCMGCCGCGGTAA` (forward) and `GGACTACNVGGGTWTCTAAT` (reverse).
- `--outdir`: a folder name, not a file. Nextflow creates it inside the folder you run from (`ampliseq_clinic/results`) and writes all results there.
- Paired-end Illumina is ampliseq's default (`--sequencing_type illumina_pe`), so you don't need to set the sequencing type.

The ready-to-run command for the test data — only the project id needs filling in.
Run it from your working folder (`ampliseq_clinic`), inside your `screen` session:

```bash
nextflow run nf-core/ampliseq \
  -r 3.1.0 \
  -profile uppmax \
  --project <UPPMAX_PROJECT_ID> \
  --input reads/samplesheet.csv \
  --primer_fwd GTGYCAGCMGCCGCGGTAA \
  --primer_rev GGACTACNVGGGTWTCTAAT \
  --outdir results
```

What to expect: a few `WARN:` lines at the start (`Unrecognized config option`, `Multi-revision strategy`, `invalid input values … --save_reference`, `No DADA2 read truncation cutoffs`) are normal and don't stop the run.
The first run also spends a few minutes on `Pulling Singularity image`.
If the run gets interrupted, run the same command again with `-resume` added.

### Track C — Arrhenius (NAISS)

- Docs: https://nf-co.re/configs/naiss (also at https://github.com/nf-core/configs/blob/master/docs/naiss.md) and NAISS's own quickstart https://user.naiss.se/arrhenius_hpc/quickstart/
- Log in with `ssh <username>@login.hpc.arrhenius.naiss.se`.
  You'll be asked for your password and then a verification code from your two-factor (2FA) app.
  No account yet? Request one in SUPR (https://supr.naiss.se/account/); it only becomes usable once you're a member of a project with an allocation on Arrhenius.
- Find your project name with `projinfo`.
  It ends in `-cpu` (e.g. `naiss2026-1-234-cpu`), and that full name, suffix included, is what you pass to `--project`.
- **Create your working (run) directory in your project's storage under `/nobackup/proj/disk/`, not in your home directory.**
  Apptainer on Arrhenius refuses to run container images from `/home`, and home is capped at 30 GiB anyway.
  Your project directory has a personal area at `/nobackup/proj/disk/<project-directory>/personal/<username>`; run `storagequota` to see which project directories you have (their names need not match your compute project from `projinfo`).
  Put your samplesheet, your `reads/` data and your `--outdir` there, using the same `pwd`/`ls`/`cd`/`mkdir` pattern from Section 3.
- Project storage has **no backup**: a deleted file is gone, and everything is deleted 90 days after the project ends.
  Copy results you want to keep somewhere else.

**Installing Nextflow — the module is too old.** Arrhenius has a `Nextflow` module, but its newest version (25.10.6) is older than the 26.04.0 that ampliseq 3.x needs.
Install your own copy instead (see the tip in Section 2); it only needs a Java module loaded first:

```bash
ml Java/21.0.11-bdist
curl -s https://get.nextflow.io | bash
mkdir -p ~/bin && mv nextflow ~/bin/
export PATH="$HOME/bin:$PATH"
nextflow -v
```

The install is a one-off, but load the Java module (`ml Java/21.0.11-bdist`) every time you log in, and inside every new `screen`/`tmux` session, before running Nextflow.
If `nextflow` isn't found in a later session, run the `export PATH=...` line again.
Apptainer is already installed system-wide, so there's no module to load for it.

**Where to run Nextflow:** on the login node, inside `screen` or `tmux`.
The `naiss` profile docs (maintained by NAISS staff) say this is fine, since the Nextflow process itself uses very few resources and only submits Slurm jobs.

Because a run can take hours, the `screen`/`tmux` part matters. These are usually described as "terminal multiplexers," but that's not really why you need one here — the feature that matters is that they let you **walk away and come back**. Start Nextflow inside one of these, detach, close your laptop lid or lose your wifi, and when you reconnect later you reattach to the exact same running session, with Nextflow still going. Without this, closing your terminal or dropping the SSH connection kills the process — which, on an hours-long run, is exactly what you don't want.

- `screen`: `screen -S ampliseq`, detach with `Ctrl-a d`, reattach later with `screen -r ampliseq`.
  New to `screen`? A quick, friendly walkthrough: https://opensource.com/article/21/4/gnu-screen-cheat-sheet — or the official manual for full reference: https://www.gnu.org/software/screen/manual/screen.html
- `tmux` (same idea, different keys, use whichever your instructor demonstrates): start a named session with `tmux new -s ampliseq`; detach with `Ctrl-b d` (press Ctrl+b, release, then press d); reattach later with `tmux attach -t ampliseq`; list running sessions with `tmux ls`.

Arrhenius has several login nodes (`arrhenius1`, `arrhenius2`, ...), and `login.hpc.arrhenius.naiss.se` may not put you on the same one each time, but a `screen`/`tmux` session lives only on the node where you started it.
Run `hostname` before you start the session and note the answer (e.g. `arrhenius1`); to reattach later, log in to that node directly (`ssh <username>@arrhenius1.hpc.arrhenius.naiss.se`).

**Running the pipeline:**

```bash
nextflow run nf-core/ampliseq \
  -r <version> \
  -profile naiss --project <your-project-ending-in-cpu> \
  ...
```

- The profile handles Slurm, Apptainer and node-local scratch for each task, so you don't need a separate `-w` scratch directory.
- It also sends any task that needs more memory than a normal node has to the `fat` partition automatically.

**Get your files uploaded to the HPC:** use `rsync` or `scp` from your own machine to copy files to Arrhenius (or back, for results).
NAISS's transfer docs, with worked examples: https://user.naiss.se/arrhenius_hpc/data_management/transfer/.
Send your fastq files into the `reads/` subdirectory of your working folder under `/nobackup/proj/disk/`.
A minimal example, from your own laptop:

```bash
rsync -av reads/ <username>@login.hpc.arrhenius.naiss.se:/nobackup/proj/disk/<project-directory>/personal/<username>/ampliseq_clinic/reads/
```

`cd` into `reads/` and `ls` afterwards to confirm what actually landed before you build your samplesheet.

### Track D (rare) — PacBio long reads + Seqera Platform

If this is you: first confirm with an instructor that ampliseq's current long-read support fits your data — check the **Introduction** tab on the ampliseq page for which sequencing types are currently supported, since this can change between versions.

- Seqera Platform docs: https://docs.seqera.io/platform
- Launching a pipeline: https://docs.seqera.io/platform/latest/getting-started/quickstart-demo/launch-pipelines
- In Seqera Platform you don't type the `nextflow run` command yourself — you pick the pipeline (`nf-core/ampliseq`), pick a compute environment, and fill in the same parameters (`--input`, `--primer_fwd`, etc.) through a generated web form.
  The form is built from the same parameter schema you looked at in Section 1, so what you learned there still applies directly.
- You'll need a configured **compute environment** in Seqera (e.g. AWS Batch) before you can launch — ask an instructor if none exists yet for the clinic.

---

## 5. When something goes wrong

Don't guess — go back to the docs in this order:

1. **Troubleshooting docs**: https://nf-co.re/docs/usage/troubleshooting — covers common Nextflow/nf-core error patterns (exit codes, memory errors, container pull failures).
2. **The specific error's exit code** — nf-core docs explain common exit codes like 137 (out of memory) and 140 (timeout), and how to raise resource limits with a small custom config.
3. **The pipeline's GitHub issues**: https://github.com/nf-core/ampliseq/issues — search before opening a new one; most errors have been hit before.
4. **nf-core Slack**: join at https://nf-co.re/join/slack, then use the `#ampliseq` channel for pipeline-specific questions, or `#helpdesk-hpc-sweden` for UPPMAX/Arrhenius-specific issues.

---

## 6. Wrap-up checklist

By the end of the clinic you should be able to point to, in the actual docs, where you'd find:

- [ ] The exact samplesheet format required
- [ ] The full parameter list and what each one does
- [ ] The right `-profile` for your machine
- [ ] How to pin a pipeline version
- [ ] Where to look first when a run fails
- [ ] Where the pipeline's output files land and what they mean (Output tab: https://nf-co.re/ampliseq/docs/output)

If you can find all six on your own by the end of the session, the clinic did its job.
