# A surrogate-assisted framework for district-scale urban morphology optimization toward reduced building energy demand

[![Journal](https://img.shields.io/badge/Journal-Applied%20Energy-2f855a.svg)](https://doi.org/10.1016/j.apenergy.2026.128294)
[![DOI](https://img.shields.io/badge/DOI-10.1016%2Fj.apenergy.2026.128294-2b6cb0.svg)](https://doi.org/10.1016/j.apenergy.2026.128294)
[![License](https://img.shields.io/badge/License-MIT-dd6b20.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-%3E%3D3.9-805ad5.svg)](https://www.python.org/)

This repository accompanies the paper **"A surrogate-assisted framework for district-scale urban morphology optimization toward reduced building energy demand"** (*Applied Energy*, 2026). It contains the public code, released geospatial layers, surrogate model assets, optimization outputs, and reproducibility notes for the district-scale urban morphology optimization workflow.

## Publication

H. Wang, Z. Wu, W. Gu, P. Liu, Q. Sun, and W. Wang, "A surrogate-assisted framework for district-scale urban morphology optimization toward reduced building energy demand," *Applied Energy*, vol. 422, Art. no. 128294, 2026. [https://doi.org/10.1016/j.apenergy.2026.128294](https://doi.org/10.1016/j.apenergy.2026.128294)

## Overview

District-scale morphology optimization requires a workflow that can generate planning-feasible urban forms, estimate building energy demand quickly, and compare competing design objectives. This repository links gene-based urban morphology encoding, surrogate-assisted energy evaluation, NSGA-II optimization, representative-solution reconstruction, and matching against real urban blocks in Xinwu District, Wuxi, China.

The current archive includes:

- a **16-cell, 250 m grid representation** for 1 km district-scale candidate blocks;
- released **Xinwu geospatial layers** for buildings, roads, land use, transport, water, urban form, built environment, and energy attributes;
- a **20-feature surrogate inference pipeline** with scalers, XGBoost model files, feature-importance outputs, and validation metrics;
- gene decoder and evaluator code for converting interpretable morphology genes into surrogate-ready features;
- released **NSGA-II frontier outputs**, multi-seed summaries, representative grids, and scatter data;
- a real-block matching interface that maps optimized representatives to user-prepared 250 m block datasets.

## Repository Structure

The codebase is organized as follows:

```text
.
|-- CoOpt/                         # NSGA-II optimization and released result analysis
|   |-- config.py                  # Scenario ranges, objectives, and optimization constants
|   |-- nsga_small.py              # Lightweight optimization smoke test
|   |-- run_nsga.py                # Main NSGA-II execution entry point
|   |-- run_multi_seeds.py         # Multi-seed optimization driver
|   |-- analyze_frontier.py        # Pareto-frontier and summary analysis
|   |-- reconstruct_representatives.py # Rebuilds representative 16-grid solutions
|   |-- plot_results.py            # Plotting helpers for optimization outputs
|   |-- scan_configs.py            # Scenario/configuration scan utility
|   |-- results/                   # Released frontiers, analyses, and representative JSON files
|   `-- test_run.py                # Small local check for the optimization workflow
|-- GeneGenera/                    # Gene encoding, decoding, calibration, and evaluation
|   |-- decoder.py                 # CellGene/GlobalGene definitions and 20-feature decoder
|   |-- evaluator.py               # Decoder + surrogate evaluation wrapper
|   |-- calibrate.py               # Optional calibration against baseline data
|   |-- calibration.json           # Released calibration parameters
|   `-- README.md                  # Module-level notes
|-- surrogate/                     # Surrogate feature pipeline and inference assets
|   |-- feature_pipeline.py        # Builds normalized 20-feature surrogate inputs
|   |-- predict_energy.py          # Loads scalers/models and predicts energy targets
|   |-- data/                      # Demo dataset, scalers, metrics, and feature importance
|   |-- models/                    # XGBoost model JSON files for three energy targets
|   `-- README.md                  # Surrogate module documentation
|-- RawData/                       # Released geospatial source layers
|   |-- DATA_SOURCES.md            # Source and provenance notes for public GPKG files
|   `-- gpkg/                      # Xinwu buildings, roads, transit, land-use, water, and grid layers
|-- RealDis/                       # Real-block matching against representative solutions
|   |-- dataset.csv.example        # Expected schema for user-prepared local matching data
|   |-- match_reals.py             # Top-N real-block similarity matcher
|   `-- README.md                  # RealDis usage notes
|-- data/                          # Release inventory and checksums
|   |-- README.md                  # Data-release summary
|   |-- catalog.yaml               # Machine-readable release catalog
|   |-- data_dictionary.md         # Field-level data notes
|   `-- rawdata-gpkg.sha256        # Checksums for released geospatial layers
|-- docs/                          # Reproducibility and usage notes
|   |-- reproducibility.md
|   `-- usage.md
|-- activate_surrogate.sh          # Convenience shell activation helper
|-- CITATION.cff                   # GitHub citation metadata
|-- LICENSE                        # MIT License
|-- requirements.txt               # Python dependency list
`-- README.md                      # Project documentation
```

## Dependencies & Installation

This public release runs the surrogate-assisted optimization workflow with Python. EnergyPlus `24.1.0` is the simulation engine used to generate the underlying building-energy labels, and is linked here for provenance; it is not required for the lightweight optimization and analysis commands unless you rebuild the upstream simulation data.

1. **Clone the repository**

```bash
git clone https://github.com/haolinwang1313/urban-morphology-energy-optimization.git
cd urban-morphology-energy-optimization
```

2. **Create a virtual environment and install Python dependencies**

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

3. **Install optional system dependencies**

Some geospatial Python packages may require native libraries such as `GDAL`, `PROJ`, and `GEOS`, depending on your platform and package source.

## Usage

Run all commands from the repository root. The released JSON, GPKG, and surrogate assets are sufficient for lightweight inspection, smoke tests, and representative-solution analysis.

### 1. Run quick checks

```bash
python -m compileall -q CoOpt GeneGenera RealDis surrogate
python CoOpt/nsga_small.py
```

### 2. Analyze released optimization outputs

```bash
python CoOpt/analyze_frontier.py
python CoOpt/reconstruct_representatives.py
```

### 3. Predict energy demand with the surrogate

```bash
python surrogate/predict_energy.py --input path/to/features.csv --output pred.csv
```

### 4. Match optimized representatives to real blocks

Prepare `RealDis/dataset.csv` using the schema in `RealDis/dataset.csv.example`, then run:

```bash
python RealDis/match_reals.py
```

The full `RealDis/dataset.csv` is user-provided because real-block matching depends on locally licensed 250 m data.

## Data Availability

See `data/README.md`, `data/catalog.yaml`, and `RawData/DATA_SOURCES.md` for the released data inventory, source notes, and checksums. This release includes public geospatial layers in `RawData/gpkg/`, surrogate tabular assets in `surrogate/data/`, model files in `surrogate/models/`, and optimization result JSON files in `CoOpt/results/`.

## Citation

If this repository is useful in your research, please cite the paper:

```bibtex
@article{wang2026morphology,
  title   = {A surrogate-assisted framework for district-scale urban morphology optimization toward reduced building energy demand},
  author  = {Wang, Haolin and Wu, Zhi and Gu, Wei and Liu, Pengxiang and Sun, Qirun and Wang, Wei},
  journal = {Applied Energy},
  volume  = {422},
  pages   = {128294},
  year    = {2026},
  doi     = {10.1016/j.apenergy.2026.128294},
  url     = {https://doi.org/10.1016/j.apenergy.2026.128294}
}
```

## License

The code, surrogate models and optimization results are licensed under the [MIT License](LICENSE). The geospatial data keep the licenses of their sources:

- Layers derived from OpenStreetMap, the 250 m grid layers and `surrogate/data/dataset_20x3.csv`: [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/), © OpenStreetMap contributors.
- Land use, building footprints and bus network: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

[Data sources and licenses](RawData/DATA_SOURCES.md) lists the source and license of each file.
