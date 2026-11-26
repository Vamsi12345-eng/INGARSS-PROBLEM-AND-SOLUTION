# Problem and Approach

## Problem statement

GeoSense Hackathon, InGARSS 2026 (Phase 1): using only NISAR L2 GCOV data, map surface water and its change between dates (stable water, new water, water loss) over the full NISAR frame around Bihar's Ganga floodplain (centre 25.5° N, 86.5° E), three ways: L-band only, S-band only and L+S combined. Show whether combining L- and S-band measurably beats either band alone, with validation and honest uncertainty.

## Data

- NISAR L2 GCOV, ascending track 98, frame 14 (about 250 × 250 km): L-band from NASA ASF, S-band from ISRO Bhoonidhi.
- Joint L+S dates in the 2026 monsoon: 14 Jul (low water), 12 Sep (peak), 18 Oct (recession). S-band GCOV starts on 14 Jul 2026.
- Polarimetry: 14 Sep descending pass (L-band quad-pol, S-band compact-pol).
- Supporting layers: Copernicus GLO-30 HAND and slope, ESA WorldCover, JRC Global Surface Water.
- Reference for validation: Sentinel-2 L2A (MNDWI) on 18 Oct and 13 Sep.

## Approach

1. **Preprocessing.** HH and HV backscatter (γ⁰) averaged in linear power to a common 20 m UTM grid; invalid samples removed with the GCOV mask. L and S share the same grid (co-registration 0.00 ± 0.05 px).
2. **One algorithm for every input.** L-only, S-only and L+S maps use the same method, training pixels and clean-up; only the input features change.
   - Split-based Kittler–Illingworth thresholding on 5 km tiles with bimodal histograms.
   - Shared training pixels: dark in both bands = water, bright in both bands = land.
   - Gaussian class models (water vs. a 3-class land mixture) with an EM-estimated prior give P(water) per pixel; L+S is a Bayesian fusion of all four channels.
   - Clean-up: HAND > 15 m or slope > 10° set to land, objects under 0.4 ha removed.
3. **Controls.** Naive L AND S / L OR S, and L-band with about 4× the looks, to test whether any gain is just "more data".
4. **Change detection.** Per-date maps compared into stable water, new water and water loss, with per-pixel confidence P(gain) = P2 (1 − P1).
5. **Validation.** Every map scored on the same clear Sentinel-2 pixels: F1, precision, recall, IoU, with 95% confidence intervals from a 5 km block bootstrap and McNemar tests.

## Result

| F1 vs Sentinel-2 | L only | S only | L+S |
|---|---|---|---|
| 18 Oct 2026 | 0.671 | 0.672 | **0.698** |
| 12 Sep 2026 (flood peak) | 0.752 | 0.774 | **0.799** |

- L+S beats both single bands on both dates; the 95% confidence intervals of the gains exclude zero.
- L-band with 4× the looks does worse, so the gain comes from the second frequency, not from more data.
- 3,774 km² of new water appeared between 14 Jul and 12 Sep (80% on cropland), and 3,273 km² receded by 18 Oct.
