# Drought propagation in central-southern Chile

Data supporting the article "Persistence rather than occurrence? When root-zone soil moisture drought becomes vegetation impact across a complex hydroclimatic gradient" (Figueiras et al., submitted to Journal of Hydrology).

Monthly drought indices and identified drought events for four catchments (Petorca, Mapocho, Cauquenes, Trancura) along an arid-to-humid gradient in central-southern Chile, 2000–2024.

## Files

**indices_by_watershed_detrended.csv**: monthly catchment-averaged drought indices.
- `cuenca`: catchment name
- `fecha`: date (YYYY-MM-DD)
- `indice`: index (SPI-1, SSMI-1, VCI)
- `Tipo`: series type ("Detrended" = linearly detrended series used in the analyses; "Original"= time series with original trends)
- `Valor_Plot`: index value

**drought_events_pooled.csv**: drought events identified with run theory and temporal pooling
(thresholds: -0.84 for SPI-1 and SSMI-1, 0.4 for VCI; maximum inter-event interval: 4 months).
- `watershed`: catchment name
- `index`: index (SPI-1, SSMI-1, VCI)
- `onset_date`, `end_date`: first and last month of the event
- `duration`: event duration (months)
- `mean_intensity`: mean index value during the event
- `severity`: cumulative deficit relative to the baseline

## Data sources
- Precipitation: CR2MET v2.5 (Boisier and Alvarez-Garreton, 2023), https://doi.org/10.5281/zenodo.7529682
- Root-zone soil moisture: ERA5-Land (Muñoz Sabater, 2019), https://doi.org/10.24381/cds.68d2bb30
- Vegetation: MODIS MOD13Q1 v061 (Didan, 2021), https://doi.org/10.5067/MODIS/MOD13Q1.061

## Licence
Creative Commons Attribution 4.0 International (CC BY 4.0)

The data in this repository are licensed under CC BY 4.0.
You are free to share and adapt the data for any purpose, provided that
appropriate credit is given by citing the associated article and dataset.

Full licence text: https://creativecommons.org/licenses/by/4.0/legalcode

## Contact
Emilia Figueiras, Universidad de Buenos Aires (efigueiras@agro.uba.ar)
