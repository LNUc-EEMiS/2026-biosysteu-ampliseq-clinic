# AGENTS.md

Teaching material for an nf-core/ampliseq clinic, written for participants who run the pipeline on their own data.

- `ampliseq-clinic-slides.qmd` (Quarto revealjs) condenses `ampliseq-clinic-instructions.md`, so a change to one usually belongs in the other.
- The clinic material covers paired-end Illumina data. `workshop-guide_ampliseq_on_arrhenius_uppmax_and_local_machine.md` is a separate PacBio (single-end) track with its own commands.
- The material targets nf-core/ampliseq 3.1.0. To update it for a newer release, read the pipeline's CHANGELOG since that version and check every parameter name, samplesheet column and the minimum Nextflow version against the new release's `nextflow_schema.json`, `assets/schema_input.json` and `nextflow.config`.
- Write one sentence per line.
