[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001794-blue)](https://doi.org/10.82901/nemar.nm001794)

# EEG-based Envisioned English Speech Dataset

Raw 14-channel EEG recordings (128 Hz sampling rate) from 31 participants, 830 BrainVision recordings in total, collected during envisioned English digit (`task-digit`) and character (`task-char`) speech tasks and converted to BIDS.

## Source
- Upstream record: https://doi.org/10.5281/zenodo.17209946 (author-uploaded Zenodo archive, version 1)
- Companion paper: Hossain et al., 2025, Machine Learning with Applications 22:100752, https://doi.org/10.1016/j.mlwa.2025.100752
- License: CC-BY-4.0 (see `LICENSE`)

## Participants and recordings

The companion paper and the Zenodo archive describe the same study but count participants differently:

- The companion paper (Hossain et al., 2025) analyzes **20 full-cohort participants**: 720 recordings, which is 20 participants × 36 envisioned trials (26 `task-char` + 10 `task-digit`).
- The author-uploaded Zenodo archive (CC-BY-4.0) contains **31 de-identified contributor groups** totaling **830 recordings**. It includes the 20 full-cohort participants above plus 11 additional digit-only contributors (10 `task-digit` recordings each, 110 recordings), published by the same study authors under CC-BY-4.0.

This BIDS dataset converts the full archive, so it reports **31 participants**, **830 BrainVision recordings**, **14 channels** per recording, and a **128 Hz** sampling rate. Upstream participant identifiers were replaced with `sub-XX` labels.

De-identified cohort mapping (labels only):

| BIDS subject | Cohort | Recordings per subject | Task content |
|---|---|---|---|
| `sub-01`..`sub-10` | Full cohort | 36 | 26 `task-char` + 10 `task-digit` |
| `sub-16`..`sub-25` | Full cohort | 36 | 26 `task-char` + 10 `task-digit` |
| `sub-11`..`sub-15` | Digit-only contributor | 10 | 10 `task-digit` |
| `sub-26`..`sub-31` | Digit-only contributor | 10 | 10 `task-digit` |

Totals: 20 × 36 + 11 × 10 = 830 recordings (520 `task-char`, 310 `task-digit`), 3.9660 hours of total recording duration (sum of `RecordingDuration` in the `_eeg.json` sidecars).

## Ethics
- Ethical approval was obtained from the University of Chittagong, and informed consent was obtained from all participants prior to data collection (Hossain et al., 2025, Machine Learning with Applications 22:100752). The approval statement is recorded in `dataset_description.json` under `EthicsApprovals`.

## Conversion
- Converted all 830 upstream recordings to BrainVision format (`.vhdr`, `.vmrk`, `.eeg`), with one `_eeg.json` sidecar and one `_channels.tsv` per recording.
- Upstream participant identifiers were pseudonymized to `sub-01`..`sub-31`.
- `participants.tsv` lists the 31 subjects; `participants.json` documents `participant_id` only.

## Events
No `*_events.tsv` tables are provided. Each recording is a single envisioned character or digit trial file, so the trial identity is encoded in the BIDS entities (`task-` and `acq-`) of the filename rather than in an events table.

## File Organization

```
.
├── dataset_description.json
├── participants.tsv
├── participants.json
├── CHANGES
├── LICENSE
├── README.md
├── .bidsignore
├── .gitignore
├── .nemar/
│   └── metadata.json
├── .github/
│   └── workflows/
│       ├── bids-validation.yml
│       ├── pr-merge.yml
│       └── version-check.yml
├── derivatives/
│   └── neuralreport/
│       ├── README.md
│       ├── dataset_description.json
│       ├── report.html
│       └── summary.json
├── sub-01/ … sub-31/
│   ├── sub-XX_scans.tsv
│   └── eeg/
│       ├── sub-XX_task-<char|digit>_acq-<label>_run-01_eeg.vhdr
│       ├── sub-XX_task-<char|digit>_acq-<label>_run-01_eeg.vmrk
│       ├── sub-XX_task-<char|digit>_acq-<label>_run-01_eeg.eeg
│       ├── sub-XX_task-<char|digit>_acq-<label>_run-01_eeg.json
│       └── sub-XX_task-<char|digit>_acq-<label>_run-01_channels.tsv
```

Each `sub-XX/eeg/` directory holds one set of BrainVision files (`.vhdr`, `.vmrk`, `.eeg`), one `_eeg.json`, and one `_channels.tsv` per recording.

Label key (`acq-` value → envisioned condition):
- `task-digit`: `acq-0`..`acq-9` = envisioned digit 0..9
- `task-char`: `acq-a`..`acq-z` = envisioned letter a..z

Every recording has `run-01`.
