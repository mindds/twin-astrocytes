# Twin astrocytes in the human cortex in Alzheimer's disease

Code and analysis workflows for the spatial transcriptomic characterization of twin astrocytes in the human cortex in Alzheimer's disease (AD).

The notebooks reproduce Figure 8 and Supplementary Figure 11 of the accompanying manuscript. Each notebook is saved with its outputs, so the code, numbers and figures can be read on GitHub without running anything.

> **Citation**: *[authors]*, *[title]*, Acta Neuropathologica (in press). DOI: *[to be added]*

## What is a twin astrocyte?

The data are from Xenium 5K (5,100-gene panel) spatial transcriptomics of the inferior temporal gyrus (Brodmann area 20) of 4 control and 4 AD donors. Cells were segmented by Xenium Onboard Analysis.

Two astrocytes form a **twin pair** when both of these hold:

* the shortest distance between their segmented cell boundaries is ≤ 0.1 µm;
* the ratio of their cell areas (larger / smaller) is ≤ 1.1.

**Singlet astrocytes** have no other astrocyte within 1 µm. Astrocytes that touch another astrocyte of dissimilar size, or that lie 0.1–1 µm from one, are excluded from the twin vs singlet comparisons.

Of 61,929 astrocytes, 1,478 are twin astrocytes and 44,848 are singlets.

## Notebooks

Run the notebooks in order: notebook 01 writes the astrocyte labels that all later notebooks use.

| Notebook | Language | Content | Figure |
|---|---|---|---|
| [01_identify_twin_astrocytes](notebooks/01_identify_twin_astrocytes.ipynb) | Python | Boundary distances between astrocytes; twin / singlet classification; counts per donor | 8b |
| [02_spatial_maps](notebooks/02_spatial_maps.ipynb) | Python | Cortical layers, astrocytes and a twin pair on DAPI; twin and singlet maps for all donors | 8a, 8c |
| [03_twin_fraction_by_layer](notebooks/03_twin_fraction_by_layer.ipynb) | R | Twin fraction per cortical layer; AD vs control (quasi-binomial GLM, age and sex adjusted) | 8d |
| [04_distance_to_plaques_and_tangles](notebooks/04_distance_to_plaques_and_tangles.ipynb) | Python | Distance of twins to amyloid-β plaques and neurofibrillary tangles vs layer-matched singlets | 8e, 8f |
| [05_pseudobulk_differential_expression](notebooks/05_pseudobulk_differential_expression.ipynb) | R | Pseudobulk DESeq2: sample similarity, twin vs singlet (layer-adjusted), AD vs control in twins and singlets | 8g, 8h, 8j, 8k, 8l |
| [06_astrocyte_umap](notebooks/06_astrocyte_umap.ipynb) | Python | Harmony-integrated UMAP; twin enrichment in UMAP bins | 8i |
| [07_cell_cycle_phase](notebooks/07_cell_cycle_phase.ipynb) | Python | Cell-cycle phase scores in twin and singlet astrocytes | Suppl. 11 |
| [08_senescence_signatures](notebooks/08_senescence_signatures.ipynb) | R | Senescence signature module scores in twin and singlet astrocytes | Suppl. 11 |

## Repository layout

```
notebooks/    analysis notebooks, saved with outputs
resources/    published gene lists used by the notebooks
data/         input data (not tracked; see below)
results/      tables and figures written by the notebooks (not tracked)
```

`resources/` contains:

* `cell_cycle_genes_Tirosh2016.txt`: S-phase (first 43) and G2/M-phase (remaining 54) genes from Tirosh et al., *Science* 2016.
* `senescence_signatures_Dehkordi2021.csv`: canonical, initiation and response senescence signatures from Dehkordi et al., *Nature Aging* 2021.

## Data

Raw and processed data are available at *[repository and accession, to be added]*.

Place them in `data/`, or point the notebooks to another folder with the `TWIN_DATA` environment variable. The notebooks expect this layout:

```
data/
├── xenium_cells.h5ad                       QC-filtered cells x 5,100 genes; raw counts in layers["counts"];
│                                           obs_names are "<Donor>_<cell_id>"
├── cell_annotation.csv                     one row per cell: Donor, Disease_Group, cell_id, x_centroid, y_centroid,
│                                           cell_area, celltype, neu_annot (neuronal subtype), final_layer (cortical layer),
│                                           Tangle_status, min_distance_to_plaque_boundary
├── donor_metadata.csv                      Donor, Disease_Group (Ctrl / AD), Age, Sex
├── cortical_layers/<Donor>.geojson         cortical layer polygons (µm; property layer_label)
├── xenium/<Donor>/                         Xenium Onboard Analysis output of each donor's section:
│                                           cell_boundaries.parquet, nucleus_boundaries.parquet, transcripts.parquet,
│                                           morphology_focus/morphology_focus_0000.ome.tif
└── reference/
    ├── BA20_astrocyte_gene_detection.csv   per gene, fraction of astrocytes with detected expression (expr_frac)
    │                                       in a BA20 single-nucleus RNA-seq reference
    └── MTG_cell_type_markers.csv           cell-type marker genes of a middle temporal gyrus snRNA-seq reference
                                            (group, gene, p_val_adj, log2fc, pct.1 in %)
```

Donor IDs have the form `Ctrl_Donor2097` and `AD_Donor1636`. Figures label them as `CTRL 2097` and `AD 1636`.

## Software

The notebooks were run with:

* **Python 3.10.16**: scanpy 1.11.5, anndata 0.11.4, numpy 1.26.4, pandas 2.2.2, scipy 1.12.0, shapely 2.0.7, geopandas 1.0.1, harmonypy 0.0.10, umap-learn 0.5.12, statsmodels 0.14.6, scikit-learn 1.7.2, matplotlib 3.8.4, seaborn 0.13.2, tifffile 2025.3.13, pyarrow 19.0.1. These are pinned in [`requirements.txt`](requirements.txt).
* **R 4.4.1**: Seurat 5.1.0, SeuratObject 5.0.2, DESeq2 1.44.0, Matrix 1.6.5, hdf5r 1.3.11, dplyr 1.1.4, tidyr 1.3.1, ggplot2 3.5.2, ggrepel 0.9.6, cowplot 1.1.3, dendextend 1.19.1. IRkernel 1.3.2 is needed to run the R notebooks in Jupyter.

To set up and run:

```bash
pip install -r requirements.txt
```

```bash
cd notebooks && jupyter nbconvert --to notebook --execute --inplace 01_identify_twin_astrocytes.ipynb
```

Run notebooks 02–08 the same way, using an R kernel for notebooks 03, 05 and 08. Random seeds are fixed in each notebook. The notebooks were run on a Linux server; no GPU is needed.

## License

Code: MIT (see [LICENSE](LICENSE)). The gene lists in `resources/` are from the cited publications.
