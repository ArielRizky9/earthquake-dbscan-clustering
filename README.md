# Global Seismic Zone Detection with DBSCAN

Spatial clustering of 16,417 global M5+ earthquakes (2016–2025) using DBSCAN with haversine distance, to identify seismic zones without specifying their number in advance.

Read the full write-up on Medium: https://medium.com/@muhammadarielrizkyy/mapping-the-worlds-seismic-zones-with-dbscan-68e4ac003105?sharedUserId=muhammadarielrizkyy

![Clustering map](results/figures/CLUSTERING_MAP.png)

## Key Results

- **255 seismic zones** identified with eps = 100 km and min_samples = 5
- **7.13%** of earthquakes classified as noise (1,170 events)
- **15.53%** is the share of the largest cluster (2,549 events), so no single zone dominates
- Clusters follow the Pacific Ring of Fire, the Alpine–Himalayan belt, and mid-ocean ridges
- Long continuous arcs can chain into a single cluster (for example the Sumatra–Java–Nusa Tenggara arc), which is a known limitation of DBSCAN

## Dataset

- **Source:** USGS ComCat (FDSN Event Web Service)
- **Period:** 13 June 2016 to 8 October 2025 (end date exclusive)
- **Minimum magnitude:** 5.0
- **Raw rows:** 16,475 · **Final rows:** 16,417
- **Cleaning:** 58 non-earthquake events removed (eruptions, nuclear explosions, landslides)
- **Completeness check:** unique IDs in the time range match the official USGS count exactly

The cached raw download is stored in `data/raw/`. The clustering output with a zone label for every earthquake is in `data/processed/`.

## Method

1. **Exploratory data analysis:** distributions, correlations, earthquakes per year, and the Gutenberg–Richter frequency–magnitude relationship (rough b-value ≈ 1.05)
2. **Feature selection:** latitude and longitude only. Depth and magnitude are excluded because the goal is geographic zones, not event strength.
3. **Distance metric:** haversine on radians, using the ball_tree algorithm, to account for Earth's curvature and the date line
4. **eps estimation:** k-distance plot (k = 5) plus a sensitivity test over eps = 50, 75, 100, 150, 300 km
5. **Selection rule:** choose the largest eps where the largest cluster is ≤ 25% of all points and noise is ≤ 20%

### Sensitivity Results

| eps (km) | Clusters | Noise (%) | Largest cluster (%) | Passes rule |
|---|---|---|---|---|
| 50 | 416 | 19.25 | 6.6 | Yes |
| 75 | 342 | 10.96 | 12.4 | Yes |
| **100** | **255** | **7.13** | **15.5** | **Yes (selected)** |
| 150 | 159 | 3.72 | 33.3 | No |
| 300 | 34 | 1.31 | 66.4 | No |

## Figures

| File | Description |
|---|---|
| `CLUSTERING_MAP.png` | Final zones on a world map (colors repeat, noise in red) |
| `CLUSTERING_MAP_INDONESIA.png` | Zoomed view of Indonesia from the same result |
| `CLUSTER_DENSITY_HORIZONTAL_LOG.png` | 39 largest zones and noise (log scale) |
| `DBSCAN_KDISTANCE.png` | k-distance plot with candidate eps values |
| `EDA_HISTOGRAMS.png` | Distributions of latitude, longitude, depth, magnitude |
| `EDA_PER_YEAR.png` | Earthquakes per year (partial years in grey) |
| `EDA_CORRELATION_HEATMAP.png` | Correlation between variables |
| `EDA_GUTENBERG_RICHTER.png` | Cumulative frequency vs magnitude |

## Project Structure

```
├── notebooks/
│   └── GeographicalAnalysis.ipynb   Main analysis notebook
├── data/
│   ├── raw/                         USGS earthquake catalog (cached download)
│   └── processed/                   Final dataset with cluster labels
├── results/
│   ├── tables/                      Cluster statistics, sensitivity table, run parameters
│   └── figures/                     EDA plots, k-distance plot, clustering maps
├── requirements.txt
├── LICENSE
└── README.md
```

## How to Run

```bash
git clone https://github.com/ArielRizky9/earthquake-dbscan-clustering.git
cd earthquake-dbscan-clustering
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebooks/GeographicalAnalysis.ipynb
```

All outputs are written automatically to `data/processed/` and `results/`. The notebook can be run from either the repo root or the `notebooks/` folder.

If the cached CSV is present in `data/raw/`, the notebook uses it. Otherwise it downloads the catalog from USGS, and results may differ slightly if the catalog has been updated since. Set `FORCE_REFRESH = True` in the configuration cell to force a new download.

The base map uses Natural Earth data through cartopy. The first run downloads it automatically. If you are offline, the map falls back to gridlines and the points still render.

## Reproducibility

Run parameters, the SHA-256 hash of the cached data, and library versions are saved to `results/tables/RUN_PARAMETERS.json`. Compare the hash to verify that you are working with the same dataset.

Environment used: Python 3.13.18, pandas 2.2.3, numpy 2.4.6, scikit-learn 1.6.1.

## Limitations

- DBSCAN connects any points within eps of each other, so continuous arcs can chain into one long cluster.
- The eps selection rule (25% and 20% thresholds) is a heuristic, not a statistical standard.
- Only M5+ events over about 9 years are used, so many diffuse areas end up as noise.
- Clusters are not official plate boundaries and are not yet validated against an active fault database.
- The clustering is spatial only. Depth and time are not included, so aftershocks can add density to a zone.

## Future Work

- More reliable b-value estimation with the maximum likelihood method
- Clustering with depth included, especially for subduction zones
- Comparison with HDBSCAN
- Temporal analysis of zone activity
- Validation against official active fault maps

## Author

Muhammad Ariel Rizky
[GitHub](https://github.com/ArielRizky9)

## License

MIT License. See the `LICENSE` file.

Data source: USGS earthquake catalog, public domain.
