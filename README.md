# ML Unsupervised Learning Playbook

A hands-on playbook for exploring unsupervised learning algorithms using scikit-learn and Python.

## Topics

| # | Topic | Folder |
|---|-------|--------|
| 1 | Clustering | `01_clustering/` |
| 2 | Dimensionality Reduction | `02_dimensionality_reduction/` |
| 3 | Anomaly Detection | `03_anomaly_detection/` |
| 4 | Association Rules | `04_association_rules/` |
| 5 | Gaussian Mixture Models | `05_gaussian_mixtures/` |
| 6 | Self-Organizing Maps | `06_self_organizing_maps/` |

## Key sklearn Sub-packages

| Sub-package | Purpose | Key Classes |
|---|---|---|
| `sklearn.cluster` | Clustering | `KMeans`, `DBSCAN`, `AgglomerativeClustering` |
| `sklearn.decomposition` | Dimensionality reduction | `PCA`, `NMF`, `TruncatedSVD` |
| `sklearn.manifold` | Non-linear dim. reduction | `TSNE`, `Isomap`, `MDS` |
| `sklearn.mixture` | Gaussian mixtures | `GaussianMixture`, `BayesianGaussianMixture` |
| `sklearn.ensemble` | Anomaly detection | `IsolationForest` |
| `sklearn.neighbors` | Outlier detection | `LocalOutlierFactor` |
| `sklearn.preprocessing` | Feature scaling | `StandardScaler`, `MinMaxScaler` |
| `sklearn.metrics` | Clustering evaluation | `silhouette_score`, `adjusted_rand_score` |

## Setup

```bash
uv sync            # install dependencies
uv run jupyter lab # launch notebooks
```
