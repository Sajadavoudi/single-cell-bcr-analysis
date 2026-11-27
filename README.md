# Single-cell Transcriptomic and B-cell Receptor Repertoire Analysis of Human PBMCs

This educational portfolio project adapts the B-cell portion of [Single-cell Best Practices](https://www.sc-best-practices.org/air-repertoire/clonotype/) to describe human B-cell populations alongside their receptor repertoire. It summarizes precomputed clonotypes and mutation annotations and displays them on an existing gene-expression UMAP. The contribution here is the B-cell-focused adaptation, execution, visualization and documentation; the original methods and upstream processing are not novel work from this project.

## Data and objectives

The input is the processed Cambridge cohort from [Stephenson et al. (2021)](https://doi.org/10.1038/s41591-021-01329-2), distributed by the public LaminDB instance `theislab/sc-best-practices` as `air_repertoire/stephenson2021_bcr_clonotypes.h5mu`, UID **9u5AeRoRPsXssywH0002** (326,684,601 bytes). It contains **13,422 cells**, **24,737 gene-expression features**, 46 donors, and paired `gex` and `airr` modalities. Both modalities have the same cell identifiers in the same order. The data file is downloaded locally and is not included in Git.

The analysis describes population composition, observed clonal expansion, primary heavy-chain constant-gene calls and V-gene mutation frequencies, and displays population and clone-size labels on the inherited transcriptomic UMAP. Upstream authors provided the quality-controlled dataset, cell labels, UMAP, mutation estimates and clonotypes; this project does not reprocess FASTQs, annotate receptors or recompute clonotypes. The upstream clonotyping procedure uses donor-aware grouping, matching V/J genes and both receptor arms, and a 15% normalized nucleotide Hamming-distance cutoff.

## Selected results

- Naive B cells account for 8,461 of 13,422 analyzed cells (63.0%). These are proportions within this quality-controlled dataset, not estimates of population prevalence.
- Clones with more than two sampled cells account for 46/299 plasmablasts (15.4%) and 63/451 IgG plasma cells (14.0%), versus 281/8,461 naive B cells (3.3%). These are descriptive cell-level summaries, not donor-level tests.
- Median primary heavy-chain V-gene mutation frequency among cells with a measurement is 5.9% for switched-memory B cells and 6.7% for IgA plasma cells, compared with 0% for naive and immature B cells.

![Observed clone sizes by cell population](figures/clonal_expansion.png)

*Observed clone-size categories within inherited B-cell populations. Clone sizes depend on sampling.*

![Median heavy-chain V-gene mutation frequency](figures/somatic_hypermutation.png)

*Median upstream mutation frequencies among cells with a measurement in each annotated population.*

![B-cell populations on the inherited UMAP](figures/bcell_umap.png)

*Existing transcriptomic UMAP colored by inherited B-cell annotations.*

## Run the notebook

On Windows with Python 3.12 and [uv](https://docs.astral.sh/uv/getting-started/installation/):

```powershell
uv venv --python 3.12
uv pip install --python .venv\Scripts\python.exe -r requirements.txt
.\.venv\Scripts\python.exe -m ipykernel install --prefix .venv --name python3 --display-name "Python 3 (single-cell BCR)"
$env:JUPYTER_PATH = Join-Path (Get-Location) '.venv\share\jupyter'
.\.venv\Scripts\python.exe -m jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=1200 notebooks\01_bcell_repertoire_analysis.ipynb
```

Run these commands from the repository root. The first run downloads the pinned public artifact through LaminDB's read-only connection and a temporary signed URL; allow approximately 327 MB of disk space and network access. The notebook saves it under `data/`, validates its file size, and reuses it on subsequent runs. It writes figures to `figures/` and summary tables to `results/`. Installed versions are pinned in `requirements.txt`; the executed environment used Python 3.12.0, Scanpy 1.12.6, Scirpy 0.26.1, MuData 0.4.1 and LaminDB 2.12.2. The upstream `environment.yml` is retained for reference only and was not used for this execution.

## Limitations

Cell-type labels and UMAP coordinates are inherited. Clone size is the number of sampled cells in a precomputed clonotype, and is affected by sampling, quality control and clonotype definition. Isotype plots use primary heavy-chain constant-gene calls; missing and ambiguous calls are shown separately. Mutation frequency depends on upstream germline reconstruction and available sequence annotations. Cells from the same donor are correlated, and the plots do not provide independent donor-level comparisons, clinical inference or evidence of causation.

## Attribution

Adapted from Theislab's [Single-cell Best Practices](https://github.com/theislab/single-cell-best-practices), commit `b95e5f555b0d73f27ee09b0469d2a17eb0d27ced`, particularly `jupyter-book/air_repertoire/clonotype.ipynb` and `jupyter-book/air_repertoire/air_repertoire.yml`. Original material: Copyright 2021 Theislab, Apache License 2.0; see [LICENSE](LICENSE). See also the [Single-cell Best Practices publication](https://doi.org/10.1038/s41576-023-00586-w), [Scirpy](https://scirpy.scverse.org/) and [Scanpy](https://scanpy.readthedocs.io/).
