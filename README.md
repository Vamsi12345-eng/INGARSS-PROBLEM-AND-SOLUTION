# **Team Drishya — Ranked #1 in Phase 1 of the GeoSense Hackathon, InGARSS 2026: NISAR L+S surface-water mapping that beats either radar band alone**

Surface water and its monsoon change over the Bihar Ganga floodplain from NISAR L- and S-band data.
Problem statement, approach and results: [PROBLEM_AND_APPROACH.md](PROBLEM_AND_APPROACH.md).

Team Drishya: Vamsi and Sushanth Seepana. Phase 2 finale (forest types, 3rd place): [INGARSS-PHASE2-FOREST-TYPES](https://github.com/Vamsi12345-eng/INGARSS-PHASE2-FOREST-TYPES).

![Water maps](results/fig_water_zoom.png)

## Code (`src/`)

| File | What it does |
|---|---|
| `fetch_nisar_l.py` | downloads L-band GCOV (NASA ASF) and converts it to 20 m |
| `bhoonidhi_s_band.py` | downloads S-band GCOV (ISRO Bhoonidhi) and converts it to 20 m |
| `gcov_to_cog.py` | GCOV HDF5 → 20 m GeoTIFFs (used by the two downloaders) |
| `fetch_ancillary.py` | HAND, slope, land cover and JRC water on the same grid |
| `fetch_s2_reference.py` | Sentinel-2 water reference for validation |
| `water_maps.py` | water maps from L-only, S-only and L+S |
| `change_maps.py` | stable water / new water / water loss between two dates |
| `validate.py` | accuracy against Sentinel-2 with confidence intervals |
| `polarimetry_quicklook.py` | polarimetric look at the 14 Sep pass |
| `make_figures.py` | figures |
| `run_analysis.sh` | runs the analysis steps in order |

## How to run

```bash
pip install -r requirements.txt
export EARTHDATA_TOKEN=...  BHOONIDHI_USER=...  BHOONIDHI_PASSWORD=...

# 1. data (about 2 h, ~30 GB free disk)
python src/fetch_nisar_l.py --direction A --dates 2026-07-14 2026-09-12 2026-10-18 --convert --delete-raw
python src/bhoonidhi_s_band.py download --convert --delete-raw --ids <S-band ids from data/inventory/nisar_S_gcov_inventory.csv>
python src/fetch_nisar_l.py --direction D --dates 2026-09-14 --convert --offdiag --delete-raw   # polarimetry
python src/bhoonidhi_s_band.py download --convert --offdiag --delete-raw --ids <14 Sep descending S-band id>
python src/fetch_ancillary.py --warp-to data/work/L/<any 20 m HHHH file>

# 2. analysis (about 45 min): water maps, change, validation, figures
./src/run_analysis.sh
```

Outputs: maps in `data/work/maps/`, accuracy and change numbers in `docs/results/`, figures in `docs/figures/`.
