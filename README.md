[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000989-blue)](https://doi.org/10.82901/nemar.nm000989)

# Early detection of distinct language development in infants of mothers with severe mental illness using fNIRS.

## What this dataset is
This is a DERIVATIVE dataset. It does not contain raw continuous fNIRS recordings. Each `*_nirs.snirf` file holds
the trial-averaged response of one infant for one condition (FieldTrip timelock average `.avg` from the authors' `.mat` files).

The Mendeley Data record says: "The .mat file contains the timeseries dataset, participants order is the same across conditions. Subjects 1:30 are exposed infants, 31:60 are controls. [...] The Time series plots forlder contains individual fNIRS data for all channels and conditions, with .m scripts for statistical analysis in Fieldtrip (version 20181231)."

The source record offers only these processed responses; the raw continuous recordings are not part of it.

## Contents
- 60 participants, 300 files. Task labels (files): exp1 (120), exp2 (180).
- Each file is one averaged response of 22.1 s sampled at 10 Hz: HbO and HbR concentration changes per channel (channels.tsv labels the unit M, mol/L; the source files do not state a unit and values are of order 1e-6 or smaller).
- Sidecars declare `RecordingType: epoched` with `EpochLength` equal to the length of the averaged response; the
  events file marks the stimulus onset inside the averaged window as stored in the source.
- Optode coordinates are 2-D layout positions from the authors' FieldTrip layout file (`capri_ale.lay`), not measured 3-D positions.

## Conversion done for NEMAR
Format conversion only: the authors' processed export was written to SNIRF (processed data type 99999) with BIDS sidecars. No filtering, averaging, baseline correction or rescaling.

## Source and licence
- Source record: https://data.mendeley.com/datasets/zcct58pryk/1 (doi:10.17632/zcct58pryk), licence CC-BY-4.0.
- Record creators: Alessandra Piatti.
- Associated paper(s): https://doi.org/10.1038/s44271-026-00475-y

## Ethics
The study was approved through North West–Greater Manchester West Research Ethics Committee (17/NW/0074) and Health Research Authority (212715). (europepmc:PMC13630572 (title-matched doi:10.1038/s44271-026-00475-y))
## SNIRF container notes
- `/nirs/probe/wavelengths` holds `[0, 0]`. The source does not state the wavelengths. The two zeros are a placeholder, not acquisition values; they are present only because some readers (for example `mne.io.read_raw_snirf`) require the field before they open a file of concentrations.
- All 300 files open with `mne.io.read_raw_snirf` (MNE-Python 1.13.2) and pass the pysnirf2 validator; the data arrays are identical to the previous version.
