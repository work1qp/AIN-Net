# Data

This directory contains the data files used as predictors and reference target for the AIN-Net near-surface specific-humidity downscaling experiments.

All model architectures in this repository use the same data and preprocessing workflow. The shared preprocessing procedure is provided in:

`../preprocessing/00_shared_preprocessing_pipeline.ipynb`

## Files included

### ERA5-derived reference target

- **File:** `ERA5_hus_daily_0p25deg_2005_2014.nc`
- **Source dataset:** ERA5
- **Field:** Derived near-surface specific humidity (`hus`)
- **Temporal resolution:** Daily
- **Period:** 2005–2014
- **Spatial resolution:** 0.25°
- **Role in this study:** Reconstruction target

The target file is a processed ERA5-derived specific-humidity dataset used directly by the final modeling workflow. The upstream ERA5 source data were obtained from the Copernicus Climate Data Store (CDS).

**ERA5 source citation:**  
Copernicus Climate Change Service (C3S), Climate Data Store (CDS), *ERA5 hourly data on single levels from 1940 to present*. DOI: https://doi.org/10.24381/cds.adbb2d47

**Licence:** Copernicus/ECMWF data are distributed under the licence stated on the CDS dataset record.

---

### CMIP6 near-surface air temperature predictor

- **File:** `tas_day_EC-Earth3-CC_historical_r1i1p1f1_gr_20050101-20141231.nc`
- **Archive:** CMIP6
- **Model:** EC-Earth3-CC
- **Experiment:** `historical`
- **Ensemble member:** `r1i1p1f1`
- **Grid:** `gr`
- **Variable:** Near-surface air temperature (`tas`)
- **Frequency:** Daily
- **Period:** 2005–2014
- **Role in this study:** Input channel 0

### CMIP6 near-surface specific-humidity predictor

- **File:** `huss_day_EC-Earth3-CC_historical_r1i1p1f1_gr_20050101-20141231.nc`
- **Archive:** CMIP6
- **Model:** EC-Earth3-CC
- **Experiment:** `historical`
- **Ensemble member:** `r1i1p1f1`
- **Grid:** `gr`
- **Variable:** Near-surface specific humidity (`huss`)
- **Frequency:** Daily
- **Period:** 2005–2014
- **Role in this study:** Input channel 1

The CMIP6 predictor fields are part of the EC-Earth3-CC historical model output archived through the Earth System Grid Federation (ESGF).

**CMIP6 source:**  
World Climate Research Programme (WCRP), Coupled Model Intercomparison Project Phase 6 (CMIP6), Earth System Grid Federation (ESGF).

**Licence:** CMIP6 model output is subject to the CMIP6 terms of use and current model-data licensing requirements. Current CMIP6 model output is distributed under Creative Commons Attribution 4.0 (CC BY 4.0), subject to the applicable attribution and citation requirements.

## Model input and target mapping

The processed model tensor is constructed using:

- **Channel 0:** CMIP6 `tas`
- **Channel 1:** CMIP6 `huss`
- **Target:** ERA5-derived specific humidity

The final model input has two predictor channels, while the reconstruction target contains one specific-humidity field.

## Temporal partitions

The study uses fixed temporal partitions:

- **Training:** 2005–2011
- **Validation:** 2012–2013
- **Testing:** 2014

Normalization parameters are fitted using the training period only and then applied to the validation and test periods.

## Notes

These files correspond to the data used by the final humidity-downscaling workflow. The repository does not redistribute the complete global ERA5 or CMIP6 archives; it contains the study-specific files required to reproduce the preprocessing and model experiments.

Please consult the main repository `README.md` for the overall execution workflow and the preprocessing notebook for the exact alignment, regridding, cropping, normalization, and tensor-construction procedures.
