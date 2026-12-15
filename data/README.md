# Data

## Data sources

This project uses single-nucleus RNA sequencing (snRNA-seq) data from eight samples processed using Cell Ranger.

The analysis requires the following Cell Ranger output files for each sample:

- metrics_summary.csv: sequencing and quality control metrics.
- raw_feature_bc_matrix.h5: raw gene expression matrix.
- filtered_feature_bc_matrix.h5: filtered gene expression matrix.

These files are obtained from the Cell Ranger output directories provided for the project.

## Data location

The original data must be stored locally and must not be uploaded to this public repository.

Each sample should have its own directory, named using its sample identifier.

The project uses the `SCWAT_DATA_DIR` environment variable to define the location of the data directory.

To configure it, create a .Renviron file in the project root and add:

`SCWAT_DATA_DIR=C:/path/to/cellranger_count`

Replace the example path with the actual location of the Cell Ranger output directories.

Restart R after modifying .Renviron to load the environment variable.

In the analysis scripts, the directory is accessed using:

```r
data_dir <- Sys.getenv("SCWAT_DATA_DIR")
```

## Data protection

Original sequencing data and other potentially sensitive information must remain outside the repository. Only this README file is tracked by Git.