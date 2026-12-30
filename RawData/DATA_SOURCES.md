# Data Sources and Licenses

The geopackages in `RawData/gpkg/` are processed layers for Xinwu District, Wuxi, China. They are clipped to the district and projected to EPSG:32650. The [MIT License](../LICENSE) of this repository covers the code, the surrogate models and the optimization results. It does not cover the data listed here, which keep the licenses of their sources.

| File in `RawData/gpkg/` | Source | License |
| --- | --- | --- |
| `xinwu_road_centerlines.gpkg`, `xinwu_road_integration.gpkg`, `xinwu_subway_stations.gpkg`, `xinwu_water_osm.gpkg` | OpenStreetMap | [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) |
| `xinwu_grid_250m.gpkg`, `xinwu_urban_form_250m.gpkg`, `xinwu_built_env_250m.gpkg`, `xinwu_transportatio_250m.gpkg`, `xinwu_energy_250m.gpkg` | Computed in this project on a grid within the OpenStreetMap district boundary, from the OpenStreetMap layers and the three datasets below | [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) |
| `xinwu_land_use.gpkg` | EULUC-China 2.0 [1] | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| `xinwu_buildings.gpkg` | 3D-GloBFP [2] | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| `xinwu_bus_network.gpkg` | Bus networks across China, 2024 [3] | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |

The feature table `surrogate/data/dataset_20x3.csv` is computed from the same layers and is also available under the ODbL 1.0.

## Attribution

If you use these data, please credit the sources:

- OpenStreetMap data: © OpenStreetMap contributors, https://www.openstreetmap.org/copyright.
- [1] Z. Li and B. Chen, "EULUC China 2.0: Essential Urban Land Use Categories Map across China for 2022," Zenodo, 2025. https://doi.org/10.5281/zenodo.15180905
- [2] Y. Che et al., "Building height of Asia in 3D-GloBFP," Zenodo, 2024. https://doi.org/10.5281/zenodo.12674244
- [3] S. G. Wang, J. Y. He, R. Ma, Z. Y. Cheng, and H. Ding, "A Comprehensive Vector Dataset of Bus Networks Across China for the Year 2024," figshare, 2025. https://doi.org/10.6084/m9.figshare.28323971

## Changes to the source data

- Land use: clipped to the district, with the parcel area added.
- Buildings: clipped to the district, with the footprint area, numeric height and approximate volume added.
- Bus network: stops, routes and topology of Wuxi, clipped to the district.
- Energy layer: EnergyPlus simulation results of this project, aggregated to the grid.

`RealEstateData.csv` and `PopulationDensityData.csv` (Zenodo, https://doi.org/10.5281/zenodo.5747686) were used in earlier experiments and are not redistributed here.
