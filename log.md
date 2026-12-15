# Project Log

## Project decisions

- The project analyses subcutaneous adipose tissue using single-nucleus RNA sequencing (snRNA-seq).
- The experimental design consists of a 2 × 4 factorial design: sex and hepatic steatosis grade (0–3).
- One donor is included in each experimental group, resulting in eight samples in total.
- Cell Ranger output metrics are inspected before starting downstream analyses.
- Original sequencing data are stored locally and excluded from the public GitHub repository.
- The data directory is configured through the SCWAT_DATA_DIR environment variable in .Renviron.
- The project uses renv to manage R package dependencies.
- Quarto is used to document and render the analysis.

## Questions and points to investigate

- Why do exonic reads predominate over intronic reads in all eight samples, despite the expected enrichment of intronic reads in single-nucleus RNA sequencing?
- Could the presence of exonic reads reflect RNA originating from outside the nuclei?
- How do raw and filtered matrices differ in terms of detected barcodes and UMIs?

These questions will guide the subsequent quality control and analysis steps.