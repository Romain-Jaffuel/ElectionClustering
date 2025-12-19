# ElectionClustering

Unsupervised exploration of constituency-level lower chamber election results using the CLEA / THEA archive.

## Abstract 

Legislative elections happen all around the world, processed using different electoral systems. Although their results can’t be compared directly, their scores, if processed, are the perfect fit for data visualisations. We can clearly witness electoral system clusters across similar countries, differences among them, and finally changes within the same countries. The results were then framed using literature to reveal the mechanics behind the electoral system. The case study of the Russian Federation reveals both the diachronic shift in the voting behaviour between two elections and the lack of data for specific countries in the dataset.

## Data
- Source: Constituency-Level Lower Chamber Elections Archive (CLEA / THEA).

## Core features (Round 1)
Quantitative variables used for embeddings:
- `pev1` eligible voters
- `vot1` cast votes
- `vv1` valid votes
- `ivv1` invalid votes
- `to1` turnout
- `cv1` candidate votes
- `cvs1` candidate vote share
- `pv1` party votes
- `pvs1` party vote share :[oaicite:4]{index=4}

## Methods
- Preprocessing: transformation + standardisation before embeddings / clustering
- Dimensionality reduction:
  - PCA (linear; first 3 components ~80% variance in the report’s setting).
  - t-SNE (non-linear; local neighbourhood preservation; used on a 20,000-row subset for compute reasons).
  - UMAP (non-linear; preserves local structure with more global organisation than t-SNE; used on a 50,000-row subset).
- Clustering:
  - KMeans (baseline; limited interpretability on this dataset in the report).
  - DBSCAN + k-distance tuning (epsilon selection via elbow / knee).

## Notebooks
- `Elections_PCA.ipynb`: PCA exploration + variance structure + baseline clustering visuals.
- `Election_tSNE.ipynb`: t-SNE embedding on a reduced sample + density-based clustering.
- `Election_UMAP.ipynb`: UMAP embedding on a larger sample + density-based clustering.

## Outputs
- Figures: distribution checks, missingness visualisations, PCA scatters, t-SNE/UMAP embeddings, cluster plots.
- Written deliverables:
  - `Report Election Clustering – BENAMAR Yassine – JAFFUEL Romain.pdf` :
  - `Presentation Elections Clustering - JAFFUEL & BENAMAR.pdf` :

## Dependencies
Main libraries used in the project are listed in the report appendix (NumPy, Pandas, Matplotlib/Seaborn/Plotly, scikit-learn, kneed, hdbscan, missingno).
