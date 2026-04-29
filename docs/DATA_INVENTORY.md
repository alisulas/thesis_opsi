# Data Inventory

What we have, what we need, what we are missing — for source domain (rich) and target domains (Indonesia, Vietnam, Thailand). Updated continuously through Phase 2.

**Data philosophy** (D011): default lean toward **satellite imagery + crop yield only**. Weather/soil added only if free + reliable + low integration overhead.

---

## Source domain candidates (rich-data)

| Country | Variable | Source | Granularity | Years | Access | Status |
|---|---|---|---|---|---|---|
| USA | Rice yield | USDA NASS Quick Stats | County | 1980-2023 | Free public API | TBD — verify Phase 2 |
| Japan | Rice yield | MAFF | Prefecture | varies | Public, partly Japanese-language | TBD if pivot needed |

## Target domain — Indonesia

| Variable | Source | Granularity | Years | Access | Status |
|---|---|---|---|---|---|
| Rice yield | BPS (Statistics Indonesia) | Provincial | TBD | Public, may need API key | TBD |

## Target domain — Vietnam

| Variable | Source | Granularity | Years | Access | Status |
|---|---|---|---|---|---|
| Rice yield | GSO Vietnam | Provincial | TBD | Public, possibly Vietnamese-language | TBD |

## Target domain — Thailand

| Variable | Source | Granularity | Years | Access | Status |
|---|---|---|---|---|---|
| Rice yield | OAE (Office of Agricultural Economics) | Provincial | TBD | Public | TBD |

---

## Satellite imagery (universal)

| Sensor | Resolution | Frequency | Access | Notes |
|---|---|---|---|---|
| MODIS (MOD13Q1, MOD09GA) | 250m-1km | 1-16 days | Google Earth Engine, free | Default backbone — NDVI / EVI / LAI time series |
| Landsat 8/9 | 30m | 16 days | GEE / USGS, free | Historical depth |
| Sentinel-2 L2A | 10m | 5 days | Copernicus / GEE, free | Likely too high-res for our compute budget |
| Sentinel-1 SAR | 10m | 6-12 days | GEE / ASF, free | Cloud-penetrating; useful for monsoon SE Asia |
| VIIRS | 375-750m | daily | NASA LAADS, free | Post-MODIS fallback |

## Crop type / mask (free)

| Source | Coverage | Notes |
|---|---|---|
| ESA WorldCereal 10m | Global, includes SE Asia | Released 2023 — relevant for masking rice pixels |
| Copernicus Global Land Cover | Global 100m | Less crop-specific |

---

## Deferred (only add if free + reliable found)

- Weather: ERA5-Land, CHIRPS, AgERA5, NASA POWER — all are free; integration overhead may still rule them out for v1
- Soil: SoilGrids 2.0, HWSD — free; useful as static features

---

## Decisions to make in Phase 2

- [ ] Source domain final choice (D004 revisit)
- [ ] Spatial unit alignment (admin-2 polygons per country)
- [ ] Temporal scope (start year, train / test years)
- [ ] Whether to include weather/soil (D011 revisit)
- [ ] Train/val/test split protocol (related to D013 decisions)
