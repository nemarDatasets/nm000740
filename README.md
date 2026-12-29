[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000740-blue)](https://doi.org/10.82901/nemar.nm000740)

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
- `MeasurementDate` and `MeasurementTime` are `"unknown"` in all 55 SNIRF files, and `SubjectID` is the participant label (`p001`..`p028`). There are no `*_scans.tsv` files.

### Omitted upstream files
- This copy contains the converted recordings only. Raw archives, native device files, behavioural logs and analysis scripts of the source are not included.

## Participants

- `participants.tsv` lists the 28 participants (`sub-p001`..`sub-p028`, `participant_id` column). Demographic and neuropsychological data per participant are not part of this copy; aggregate cohort statistics reported in Schwartz & Meier (2026) are N = 28 adults aged 18–29 years (mean age 23.1, SD 3.1 years).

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

The montage tables in `derivatives/fnirs-montage/` and the conversion checks in `code/qc/` cover the 55 SNIRF runs. The report in `derivatives/neuralreport/report.html` covers all 55 recordings across the 28 participants. The original conversion reports in `code/review/` describe that same 55-recording snapshot. Processing and retrieval dates in provenance records refer to the conversion workflow.

## Channel quality notes

- **Marked `bad`:** 97 of 5,720 channel series, in 32 of 55 recordings, with the reason in `status_description`. Six were marked before: `S2_D17` at both wavelengths in both runs of `sub-p016`, and `S8_D19` at 760 nm in both runs of `sub-p024`. The other 91, in 30 recordings, receive too little light: 26 are below 0.1% and 65 below 1% of the recording's typical channel intensity in most of the recording, and neither of two tests finds a heartbeat. 83 of these 91 are short-separation channels (`D16` to `D23`), most often `S8_D19`, `S16_D23` and `S10_D21`.
- **Weak, but still `good`; check before use:** 12 channel series show a heartbeat in at least one test: `sub-p004 run-2` S6_D18 (760 nm); `sub-p006 run-1` S16_D23 (760 nm); `sub-p009 run-1` S16_D12 (760 nm); `sub-p009 run-2` S16_D12 (760 nm); `sub-p011 run-1` S16_D23 (850 nm); `sub-p011 run-2` S14_D22 (850 nm); `sub-p019 run-2` S8_D19 (850 nm); `sub-p021 run-1` S10_D21 (760 nm); `sub-p023 run-1` S16_D12 (760 nm); `sub-p023 run-2` S16_D12 (760 nm); `sub-p028 run-1` S8_D5 (760 nm); `sub-p028 run-2` S8_D5 (760 nm). In five recordings the heartbeat test does not work, so 20 weak channel series there could not be judged: `sub-p014 run-2` S16_D23 (760 and 850 nm), S2_D17 (760 and 850 nm), S8_D19 (760 and 850 nm); `sub-p016 run-1` S5_D7 (760 nm); `sub-p016 run-2` S5_D7 (760 nm); `sub-p018 run-1` S10_D21 (760 and 850 nm), S2_D17 (760 and 850 nm), S8_D19 (760 and 850 nm); `sub-p018 run-2` S10_D21 (760 and 850 nm), S2_D17 (760 and 850 nm), S8_D19 (760 and 850 nm).
- Method: the typical intensity is the median over the channels of a recording. The heartbeat was searched between 0.8 and 2 Hz with two tests, a peak in the spectrum and a pulse in step with the bright channels.
- No channel is constant for part of a recording: the longest unchanged stretch is shorter than 0.4 s. All signal arrays are preserved unmodified.
