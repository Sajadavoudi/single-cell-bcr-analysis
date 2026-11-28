# Single-Cell Transcriptomics, BCR Repertoire and Spatial Analysis

Four reproducible educational workflows adapt published tutorials for single-cell and spatial analysis. This portfolio contributes the adaptation, execution, visualization and documentation; the methods and upstream processed annotations are credited to their original authors. The four datasets describe **different biological samples** and are not combined into one study.

## Completed analyses

| Module | Dataset and analysis | Executed report |
| --- | --- | --- |
| B-cell repertoire | Stephenson et al. Cambridge PBMC B cells: 13,422 cells from 46 donors. Summarizes precomputed clonotypes, isotypes and V-gene mutation; displays inherited transcriptomic UMAP. | [Python notebook](notebooks/01_bcell_repertoire_analysis.ipynb) |
| PBMC scRNA-seq | 10x Genomics PBMC3K: 2,700 input barcodes; 2,638 cells and 13,714 genes after tutorial filtering. Seurat QC, normalization, feature selection, PCA, clustering, UMAP and marker-based provisional labels. | [R Markdown](notebooks/02_scrna_seq_seurat.Rmd) · [executed HTML](notebooks/02_scrna_seq_seurat.html) |
| BCR–GEX integration | Turner et al. influenza-vaccination lymph-node training subset: 3,729 GEX cells and 6,196 receptor-chain records. Matches 2,753 GEX cells to a unique heavy-chain record, then summarizes inherited clones, isotypes and mutation. | [R Markdown](notebooks/03_bcr_seurat_integration.Rmd) · [executed HTML](notebooks/03_bcr_seurat_integration.html) |
| Xenium spatial | Official Squidpy Xenium Prime cervical cancer example: a small cropped region with 94 cells and 5,101 gene-expression feature columns; 2,879 features have at least one count. The 19,479 stored points include 17,676 gene points and 1,803 non-gene/control points. Inspects SpatialData, computes expression clusters and a spatial neighbor graph, and displays EPCAM and tissue coordinates. | [Python notebook](notebooks/04_xenium_spatial_analysis.ipynb) |

The original 3.96 GB Single-cell Best Practices Xenium artifact was replaced by Squidpy's official small example to fit local resources. It is a cervical tissue example, not a B-cell PBMC dataset.

## Selected observations

- In the BCR PBMC dataset, 15.4% of plasmablasts and 14.0% of IgG plasma cells belong to clonotypes with more than two sampled cells, versus 3.3% of naive B cells. Median measured V-gene mutation frequency was 5.9% in switched-memory B cells and 6.7% in IgA plasma cells, versus 0% in naive and immature B cells.
- The PBMC3K Seurat analysis found a 344-cell cluster expressing the B-cell markers `MS4A1` and `CD79A`. Cell labels are broad, marker-based interpretations and have not been independently validated.
- The Turner training data contain 3,000 heavy-chain records with a constant-region call; 2,753 matched GEX cells. The example's two pseudo-subjects derive from **one donor** and are not independent patients.
- In the small Xenium crop, 21 of 94 cells have detected `EPCAM` counts; expression clusters change with clustering resolution and are not validated cell types.

![BCR clonal expansion](figures/clonal_expansion.png)

*Observed clone-size categories within inherited B-cell populations.*

![Seurat marker dot plot](figures/seurat/immune_marker_dotplot.png)

*Canonical immune marker expression by PBMC3K cluster; circle size indicates the fraction of cells expressing each gene.*

![BCR-positive UMAP](figures/immcantation/bcr_positive_umap.png)

*Matching heavy-chain records to cells on the inherited Turner training-data UMAP.*

![Xenium clusters](figures/spatial/spatial_clusters.png)

*Exploratory expression clusters plotted at spatial coordinates in the small Xenium tissue region.*

## Reproduction

Run commands from the repository root. Datasets, local environments and package libraries are ignored by Git. First runs download the public source datasets; network access is required.

**B-cell repertoire, Python:** install Python 3.12 and [uv](https://docs.astral.sh/uv/getting-started/installation/), then:

```powershell
uv venv --python 3.12
uv pip install --python .venv\Scripts\python.exe -r requirements.txt
.\.venv\Scripts\python.exe -m ipykernel install --prefix .venv --name python3 --display-name "Python 3 (single-cell BCR)"
$env:JUPYTER_PATH = Join-Path (Get-Location) '.venv\share\jupyter'
.\.venv\Scripts\python.exe -m jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=1200 notebooks\01_bcell_repertoire_analysis.ipynb
```

The input artifact is pinned to `9u5AeRoRPsXssywH0002` on the public, read-only `theislab/sc-best-practices` LaminDB instance; it is 326,684,601 bytes. The notebook loads precomputed results and does not perform clonotyping. The original `environment.yml` is retained for reference; the executed environment uses `requirements.txt`.

**R modules:** the reports were rendered on Windows with R 4.3.2, Seurat 5.2.1, SeuratObject 5.0.2, and Pandoc from RStudio. Exact runtime package versions appear in `results/seurat/sessionInfo.txt` and `results/immcantation/sessionInfo.txt`. Install Seurat, patchwork and rmarkdown into a project library using R 4.3 Windows binaries, make Rscript available on PATH, and have Pandoc available. The R session records package versions but is not a dependency lockfile. For example:

```powershell
New-Item -ItemType Directory -Force .Rlib | Out-Null
$env:R_LIBS_USER = Join-Path (Get-Location) '.Rlib'
Rscript -e "install.packages(c('Seurat','patchwork','rmarkdown'), repos='https://cloud.r-project.org', type='binary')"
# Set RSTUDIO_PANDOC to the folder containing pandoc.exe if it is not on PATH.
Rscript -e "rmarkdown::render('notebooks/02_scrna_seq_seurat.Rmd', knit_root_dir=getwd())"
Rscript -e "rmarkdown::render('notebooks/03_bcr_seurat_integration.Rmd', knit_root_dir=getwd())"
```

The first report downloads the [10x PBMC3K filtered matrix](https://cf.10xgenomics.com/samples/cell/pbmc3k/pbmc3k_filtered_gene_bc_matrices.tar.gz); the second obtains its RDS files from the [official Zenodo training record](https://doi.org/10.5281/zenodo.10028129).

**Xenium, separate Python environment:**

```powershell
uv venv --python 3.12 .venv-spatial
uv pip install --python .venv-spatial\Scripts\python.exe -r requirements-spatial.txt
.\.venv-spatial\Scripts\python.exe -m ipykernel install --prefix .venv-spatial --name spatial-bcr --display-name "Python (spatial)"
$env:JUPYTER_PATH = Join-Path (Get-Location) '.venv-spatial\share\jupyter'
.\.venv-spatial\Scripts\python.exe -m jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=1200 notebooks\04_xenium_spatial_analysis.ipynb
```

The spatial example downloads via `squidpy.datasets.cells`. Figures and summary tables are written to their respective subdirectories under `figures/` and `results/`.

GitHub displays the HTML report files as source rather than rendering them as web pages. To view a report with plots, download the `.html` file and open it in a browser, or render its `.Rmd` source locally using the commands above. The HTML files contain their figures; internet access may still be needed for MathJax-rendered equations.

## Limitations

The BCR clonotypes, mutation frequencies, cell labels and embeddings used by modules 1 and 3 were computed upstream. Module 2 performs new preprocessing and clustering but uses a single sample and provisional marker-based labels. In module 4, clusters are exploratory and spatial proximity does not establish interactions. Cell-level observations are not independent donor-level replicates. None of these analyses runs IgBLAST, IMGT annotation, raw FASTQ processing or a complete Immcantation pipeline.

## Sources and licenses

- [Single-cell Best Practices](https://github.com/theislab/single-cell-best-practices), commit `b95e5f555b0d73f27ee09b0469d2a17eb0d27ced`; Copyright 2021 Theislab, Apache 2.0. See [LICENSE](LICENSE), the [full Apache 2.0 license](licenses/Apache-2.0.txt) and the [methods publication](https://doi.org/10.1038/s41576-023-00586-w).
- [Stephenson et al. (2021)](https://doi.org/10.1038/s41591-021-01329-2), source of the PBMC B-cell dataset.
- [Seurat guided PBMC3K tutorial](https://satijalab.org/seurat/articles/pbmc3k_tutorial.html), [source](https://github.com/satijalab/seurat/blob/master/vignettes/pbmc3k_tutorial.Rmd); Seurat authors, [MIT license](licenses/seurat-MIT.txt).
- [Immcantation BCR–Seurat tutorial](https://immcantation.readthedocs.io/en/stable/getting_started/BCR_Seurat_tutorial.html), [source](https://github.com/immcantation/immcantation/blob/master/training/BCR_Seurat_tutorial.Rmd); AGPL-3.0, reproduced in [licenses](licenses/immcantation-AGPL-3.0.txt). Training data: [Zenodo record](https://doi.org/10.5281/zenodo.10028129).
- [Squidpy](https://squidpy.readthedocs.io/) and [SpatialData](https://spatialdata.scverse.org/); [construction of the Xenium `cells` example](https://spatialdata.scverse.org/projects/tutorials/en/latest/notebooks/examples/create_cells_dataset.html).
