# PharmacoMEG 1/f data (Muthukumaraswamy et al., 2018)

## Overview

Resting-state whole-head CTF MEG recordings (`ManufacturersModelName` `CTF-275`) sampled at `1200 Hz` (sidecar `SamplingFrequency` 1200.0 for all 136 recordings; channel metadata lists a 0–600 Hz band). The per-recording BIDS channel count is `271`, `272`, or `273`, not a fixed `272` (see Recording summary below). The data cover `68` healthy participants with `136` paired active-drug and placebo crossover sessions (`ses-drug`, `ses-placebo`) from four pharmaco-MEG studies: ketamine (`sub-ket01`–`sub-ket18`), LSD (`sub-lsd01`–`sub-lsd15`), perampanel (`sub-pmp01`–`sub-pmp20`), and tiagabine (`sub-tgb01`–`sub-tgb15`). They were converted from FieldTrip `.mat` structures in Harvard Dataverse `10.7910/DVN/9Q1SKM` (`CC0-1.0`; Muthukumaraswamy & Liley, 2018, *NeuroImage*).

## Recording summary

- **Participants**: `68` (`participants.tsv`, 68 rows, with `study_cohort` and `drug_regimen`).
- **Sessions**: `136` (`ses-drug` and `ses-placebo` for each participant).
- **Recordings**: `136` MEG `.fif` files (`task-rest`, one per session), totalling about `18.67` hours of continuous data (sum of sidecar `RecordingDuration`).
- **Sampling rate**: `1200 Hz` for every recording.
- **Channels per recording**: `271`, `272`, or `273` MEG channels. `MEGChannelCount` in each `*_meg.json` matches the row count of its `*_channels.tsv`. Of the 136 recordings, 72 have `271` channels, 34 have `272`, and 30 have `273`. By cohort: all LSD (30) and perampanel (40) recordings have `271`; all tiagabine (30) recordings have `273`; ketamine (36) recordings have `272`, except that `sub-ket12` and `sub-ket16` each have one `271` session and one `272` session. Every channel is typed `MEGMAG` with a `600.0` Hz high cutoff. The upstream record names the CTF 275-channel system, but the reason each recording exports fewer than 275 channels is not stated in the upstream record, so no reason is given here.
- **Gradient compensation**: `SoftwareFilters.SpatialCompensation.GradientOrder` is `0` in every `*_meg.json` sidecar. No synthetic third-order gradiometer compensation is recorded there.
- **Events**: there are no `*_events.tsv` tables. These are continuous resting-state recordings (`RecordingType: "continuous"`), with no task event markers. Session identity is given by the `ses-drug` / `ses-placebo` directory and the `*_scans.tsv` files.

## Subset Scope, Subject De-Identification, and Format Conversion Rationale

This NEMAR repository converts all 136 `.mat` recordings deposited in `10.7910/DVN/9Q1SKM` (`KET_*`: 36 files across 18 participants; `LSD_*`: 30 files across 15 participants; `PMP_*`: 40 files across 20 participants; `TGB_*`: 30 files across 15 participants) into header-anonymized BIDS-MEG `.fif` files (`ses-drug` and `ses-placebo`, `task-rest`) with `Manufacturer = "CTF"` and `ManufacturersModelName = "CTF-275"`. Upstream `<DDMMYY>_<num>` date-coded subject tokens are replaced deterministically by cohort-indexed BIDS participant identifiers (`sub-ket01`..`sub-ket18`, `sub-lsd01`..`sub-lsd15`, `sub-pmp01`..`sub-pmp20`, `sub-tgb01`..`sub-tgb15`). Per Muthukumaraswamy & Liley (2018, Sec. 2.1–2.2 & Appendix A), the upstream `.mat` files store continuous 1200 Hz sensor-space MEG (`ft_preprocessing`) after gross-artifact and cardiac/ocular component cleaning in FieldTrip (`DatasetType = "derivative"` sensor-space release matching Appendix A).

## Directory layout

```
PharmacoMEG 1/f data/
├── dataset_description.json      # BIDS dataset metadata (Version 1.0.1)
├── README.md                     # this file
├── CHANGES                       # version history
├── LICENSE                       # CC0-1.0 full text
├── participants.tsv              # 68 participants: participant_id, study_cohort, drug_regimen
├── participants.json             # column descriptions
├── .bidsignore
├── sub-<label>/                  # 68 participant folders (sub-ket01..18, sub-lsd01..15, sub-pmp01..20, sub-tgb01..15)
│   └── ses-<drug|placebo>/
│       ├── sub-<label>_ses-<drug|placebo>_scans.tsv
│       └── meg/
│           ├── sub-<label>_ses-<drug|placebo>_task-rest_meg.fif          # 136 recordings (git-annex content)
│           ├── sub-<label>_ses-<drug|placebo>_task-rest_meg.json         # acquisition sidecar
│           ├── sub-<label>_ses-<drug|placebo>_task-rest_channels.tsv     # per-channel metadata
│           └── sub-<label>_ses-<drug|placebo>_coordsystem.json           # coordinate system
└── derivatives/
    └── neuralreport/             # NeuralReport quality-control summary (see Derivatives)
        ├── README.md
        ├── dataset_description.json
        ├── report.html
        └── summary.json
```

## Ethics Provenance and Source Links

- **Ethics Provenance**: Muthukumaraswamy & Liley (2018, *NeuroImage*, Sec. 2.1) re-analyse resting-state crossover MEG recordings from four previously published human pharmaco-MEG studies: tiagabine (`Nutt et al., 2015`, `10.1016/j.neuropharm.2014.08.017`), ketamine (`Muthukumaraswamy et al., 2015`, `10.1523/JNEUROSCI.0903-15.2015`), perampanel (`Routley et al., 2017`, `10.1177/0269881117736915`), and LSD (`Carhart-Harris et al., 2016`, `10.1073/pnas.1518377113`). Ethics details are referred to those primary study articles rather than stated as an omnibus approval in `10.1016/j.neuroimage.2018.06.068`. No approval statement was verified for this release, so `dataset_description.json` omits `EthicsApprovals`.
- **Upstream Dataset**: https://doi.org/10.7910/DVN/9Q1SKM (`CC0-1.0`, version 1)
- **Companion Article**: https://doi.org/10.1016/j.neuroimage.2018.06.068

## Derivatives

- `derivatives/neuralreport/`: Automated quality-control summary (`report.html` self-contained inline SVG, `summary.json`, `dataset_description.json`, `README.md`; 0 external image assets). Generated by NeuralReport.

## Ethics

No ethics approval statement was found in the upstream registry record (`10.7910/DVN/9Q1SKM`), and none could be verified from the linked publication, so this release makes no ethics approval claim. The primary study articles listed under Ethics Provenance and Source Links are the places to check for each study's approval.


## Verified Primary-Study Ethics Approvals
All four primary pharmaco-MEG studies combined in Muthukumaraswamy & Liley (2018, `10.1016/j.neuroimage.2018.06.068`) obtained human research ethics approval and informed consent: tiagabine (`Nutt et al., 2015`, `10.1016/j.neuropharm.2014.08.017`) and perampanel (`Routley et al., 2017`, `10.1177/0269881117736915`, `PMC5987991`) were approved by the **UK National Research Ethics Service (South East Wales)**; LSD (`Carhart-Harris et al., 2016`, `10.1073/pnas.1518377113`, `PMC4855588`) was approved by the **National Research Ethics Service committee London-West London**; and ketamine (`Muthukumaraswamy et al., 2015`, `10.1523/JNEUROSCI.0903-15.2015`) was approved by a **UK National Health Service research ethics committee**.
