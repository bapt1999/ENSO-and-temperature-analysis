# ENSO and Global Temperature Analysis

This project explores the relationship between El Niño-Southern Oscillations (ENSO) cycles and global temperature anomalies from 1950 to present (May 2026) using publicly available climate datasets.

The notebook:
- visualizes ENSO phases using the Oceanic Niño Index (ONI),
- identifies El Niño and La Niña events,
- overlays these events onto global temperature anomaly data,
- and examines the relationship between ENSO variability and short-term global temperature fluctuations.

## Motivation

This analysis was motivated by recent forecasts of a potentially strong upcoming El Niño event and an interest in examining historical underlying climate data directly.

## Data Sources

### ENSO Data
- NOAA Oceanic Niño Index (ONI)

### Global Temperature Data
- NASA GISS: Global Temperature Anomaly

## Files

- `enso_analysis.ipynb` — main notebook
- `ENSO.csv` — ENSO / ONI dataset
- `GLB.Ts+dSST.csv` — NASA global temperature anomaly dataset

## Main Visualization

The notebook generates an ENSO oscillation plot and a global temperature anomaly graph with El Niño and La Niña periods highlighted.

## Requirements

Python libraries used:
- pandas
- matplotlib
