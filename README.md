# Metaphor Task Data from Younger Adults: fNIRS recordings

[![Paper DOI](https://img.shields.io/badge/Paper%20DOI-10.1016%2Fj.neuropsychologia.2026.109567-blue)](https://doi.org/10.1016/j.neuropsychologia.2026.109567)

This BIDS-NIRS conversion contains 55 raw fNIRS runs from 28 younger adults performing the metaphor task. Anna Schwartz and Erin Meier released **"Metaphor Task Data from Younger Adults"** on the Open Science Framework (`https://osf.io/s7pt6`, snapshot version `2026-08-23`).

## Source

- **Source title**: `"Metaphor Task Data from Younger Adults"`
- **Source URL & pinned version**: https://osf.io/s7pt6 (OSF component `s7pt6`, snapshot modified `2026-08-23`)
- **Creators**: Anna Schwartz; Erin Meier
- **License**: `CC-BY-4.0` (`https://creativecommons.org/licenses/by/4.0/legalcode`)
- **Companion publication**: Schwartz, A. M., & Meier, E. L. (2026). *The neural correlates of novel versus familiar metaphors in healthy young adults: A functional near-infrared spectroscopy study*. *Neuropsychologia*, 109567. https://doi.org/10.1016/j.neuropsychologia.2026.109567

## At a glance

- **Modality & data state**: Raw continuous-wave fNIRS (`DatasetType: "raw"`, SNIRF `dataType` 1 `NIRSCWAMPLITUDE` at 760 and 850 nm)
- **Participants**: 28 younger adults (`sub-p001` through `sub-p028`, 0 BIDS session levels)
- **Recordings & duration**: 55 SNIRF recordings (2 runs `run-1` and `run-2` for 27 participants, and `run-1` only for `sub-p027`, `task-metaphor`), 7.39 hours total
- **Device & sampling rate**: Two daisy-chained NIRx NIRSport2 8x8 systems (EasyCap 10-20 montage), `7.63 Hz` (`7.62939 Hz` rounded `SamplingFrequency` measured from SNIRF time vectors)
- **Channels per recording**: `104` `NIRSCWAMPLITUDE` channels per recording (`52` source-detector pairs across `16` sources and `23` detector indices `D1`–`D23` x `2` wavelengths 760 and 850 nm)
- **Derivatives included**: `derivatives/fnirs-montage/` (optode/channel montage tables) and `derivatives/neuralreport/` (4-file NeuralReport QC summary)

## Conversion and scope (converted vs. omitted)

### Converted into BIDS
- 55 fNIRS runs across all 28 participants (`sub-p001`..`sub-p028`): `run-1` and `run-2` for 27 participants, and `run-1` only for `sub-p027` (`sub-p027` `run-2` was removed because upstream `Run2` duplicated `Run1` signals). Upstream SNIRF files were converted preserving raw continuous-wave sample arrays, probe geometry, stimulus tables, and auxiliary motion series (`aux` accelerometer/gyroscope channels).
- Acquisition privacy scrubbing: `/nirs/metaDataTags/MeasurementDate` and `MeasurementTime` in all 55 BIDS SNIRF files are set to `"unknown"`, `SubjectID` is set to the pseudonymized participant code (`p001`..`p028`, corresponding to `sub-p001`..`sub-p028`), and no `*_scans.tsv` timestamps are shipped.

### Omitted upstream files
- The current tree contains the converted recordings only, without a second copy of the native release. Uncoarsened upstream archive and native files (raw `.zip` bundles, native NIRx `.hdr`/`.wl1`/`.wl2`/`.tri`/`.acc`/`_probeInfo.mat`/config JSON files, duplicate Homer `.nirs` and raw `.snirf` files, PsychoPy behavioral `.csv` logs and `.docx` notes, group analysis R scripts, `Compiled_Demo_Test_Data_YoungAdults.xlsx`, and subject ID crosswalk tables) are omitted to prevent day-level timestamp and indirect-identifier exposure. See the OSF source above for the original material.

## Participants

- `participants.tsv` lists the 28 participants (`sub-p001`..`sub-p028`, `participant_id` column). Per-participant demographic and neuropsychological workbook columns are omitted for privacy; aggregate cohort statistics reported in Schwartz & Meier (2026) are N = 28 adults aged 18–29 years (mean age 23.1, SD 3.1 years).

## Channels, optodes, and reconciliation with paper prose

- Each `*_channels.tsv` lists 104 channels. Each `*_nirs.json` reports `NIRSChannelCount = 104` (52 source-detector pairs at 760 nm and 850 nm), `NIRSSourceOptodeCount = 16`, and `NIRSDetectorOptodeCount = 23` at `SamplingFrequency = 7.63 Hz` (`7.62939 Hz` rounded).
- Reconciliation with Schwartz & Meier (2026):
  1. **Channels & detectors**: The paper reports 16 physical detectors forming 44 long-separation channels plus 8 short-separation channels (8 mm bundle). In NIRx Aurora/SNIRF exports, the 8 short-separation bundle channels are indexed as virtual detectors `D16`–`D23` (`15 + 8 = 23` detector indices; `44 + 8 = 52` pairs x 2 wavelengths = `104` channels per recording).
  2. **Sampling rate**: The paper prose mentions 11.2 Hz, whereas the actual recorded SNIRF time vectors in OSF `s7pt6` sample uniformly at `7.63 Hz` (`7.62939 Hz`) across all 55 runs; raw time vectors are preserved unaltered.
  3. **Run numbering**: `run-1` and `run-2` match upstream `Run1` and `Run2` folders.

## Events

- 3,300 event rows across 55 `*_events.tsv` files (60 stimulus events per run).
- Condition mapping (`trial_type` in `task-metaphor_events.json`, derived from upstream PsychoPy logs): `1` = `MetFam` (familiar metaphor sentence), `2` = `LitFam` (familiar literal sentence), `3` = `MetNov` (novel metaphor sentence), `4` = `LitNov` (novel literal sentence).

## Licence and ethics

- **License**: `CC-BY-4.0` (verified via OSF API on component `s7pt6`; full official text in `LICENSE`).
- **Ethics approval** (verbatim from Schwartz & Meier, *Neuropsychologia*, 2026, participant consent statement):
  > "All participants provided written consent in accordance with the policies of the Declaration of Helsinki of 1975 and the procedures approved by the Institutional Review Board at Northeastern University under protocol #21-06-11."

## Quality control and provenance

The current tree contains 55 SNIRF recordings and no native NIRx headers or archives. Earlier commits include native files and older recording headers. The current SNIRF files were rebuilt in fresh containers to remove residual acquisition dates and clock times.

The montage tables in `derivatives/fnirs-montage/` and the conversion checks in `code/qc/` cover the 55 SNIRF runs. The report in `derivatives/neuralreport/report.html` covers all 55 recordings across the 28 participants. The original conversion reports in `code/review/` describe that same 55-recording snapshot. Processing and retrieval dates in provenance records refer to the conversion workflow.

## Channel quality notes

- In `sub-p024` (both `run-1` and `run-2`), channel `S8_D19` (760 nm) is marked `bad` (`status_description`: `zero_or_no_signal`).

- In `sub-p016` (both `run-1` and `run-2`), channel `S2_D17` (760 nm and 850 nm) is marked `bad` (`status_description`: `zero_or_no_signal`).
- No channel is constant for part of a recording: in all 55 recordings (5,720 channel series), the longest unchanged stretch is shorter than 0.4 s. An earlier version of this file mentioned ten partially flat channels; a new measurement did not confirm them.
- In `sub-p024`, the 850 nm series of `S8_D19` is also very weak in both runs, but it varies and keeps the status `good`. All signal arrays are preserved unmodified.
