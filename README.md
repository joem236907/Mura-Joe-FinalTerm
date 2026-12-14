# Cancer Data Analysis

## Requirements
- **R** (>= 4.0)
- **R Packages**: `ggplot2`, `class`, `caret`, `patchwork`, `knitr`, `rmarkdown`
- **Pandoc** (bundled with RStudio, or installed separately for command-line knitting)

## Input Data Setup
1. Obtain the supplied `data.csv` (206 MB) and `labels.csv` from the course materials "Final-term Assignment" file.
2. Place both files inside the `data/` directory (`data/data.csv` and `data/labels.csv`). Note: `data/data.csv` is excluded from Git tracking via `.gitignore` due to its size.

## How to Run
Open `analysis.Rmd` in RStudio and click **Knit**, or run from the project root in R:
```r
rmarkdown::render("analysis.Rmd")
```

## Expected Outputs
- **Report**: `analysis.html` (self-contained HTML report)
- **Tables (`results/`)**:
  - `results/cancer_sample_counts.csv`
  - `results/high_expression_samples.csv`
  - `results/expression_category_counts.csv`
  - `results/knn_raw_vs_filtered_metrics.csv`
  - `results/knn_raw_vs_filtered_confusion.csv`
  - `results/sessionInfo.txt`
- **Figures (`figures/`)**:
  - `figures/top_two_variable_genes.pdf`
  - `figures/pca_cancer_types.pdf`
  - `figures/variable_gene_by_cancer.pdf`
  - `figures/knn_pca_comparison.pdf`