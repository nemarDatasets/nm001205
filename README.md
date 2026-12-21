[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001205-blue)](https://doi.org/10.82901/nemar.nm001205)

# Fast phonetic learning in infants

## What this dataset is

BIDS raw EEG dataset of 22 infant participants (`sub-1008` to `sub-1044`). It contains 42 BioSemi BDF EEG recordings at 512 Hz, all with task label `oddball`. The recordings come from a mismatch-response (MMR) discrimination test given after distributional vowel training. The total recording duration is about 11.7 hours, measured from the file headers.

The source is the Figshare record "Fast phonetic learning in infants", version 3 (https://doi.org/10.6084/m9.figshare.1157812.v3). The associated publication is Wanrooij, Boersma & Van Zuijen (2014), Frontiers in Psychology 5:77 (https://doi.org/10.3389/fpsyg.2014.00077).

## Subset: 42 of the 44 upstream BDF files

The upstream record holds 44 BDF EEG files, two per infant (a first-half "a" file and a second-half "b" file). This deposit contains 42 of them:

- Omitted: the first-half file of source ID 1013 and the second-half file of source ID 1019.
- Included for those two infants: `sub-1013` `run-02` (second half) and `sub-1019` `run-01` (first half).
- The reason for the two omissions is not recorded in this repository. No signal reconversion was done for them.

The upstream record also contains non-recording files (one .csv, one .pdf, one .txt and one .xlsx, as listed in the earlier conversion notes). These are not part of this deposit. `participants.tsv` lists subject labels only; no demographics are added.

Infants with two files in the upstream record appear as two runs (`run-01`, `run-02`). Infants with only one file in the release have only one run.

## Naming

- Subject labels (`sub-<label>`) come from the upstream file and folder names. Each subject is one infant.
- `task-oddball` comes from the upstream record description, which says the mismatch response was measured in an oddball paradigm. The upstream file names carry no task name. `oddball` is the only task label.
- There are no session labels.

## Event triggers

No `*_events.tsv` files are included in this release. Trigger information is stored in the `Status` channel of each BDF file. In `*_channels.tsv` this channel has type `TRIG` and sampling frequency 512 Hz. Event codes are not decoded or tabulated in this release, and there is no label-to-condition key.

## Channels and sampling

- Each `*_channels.tsv` has 80 rows: 77 `EEG`, 1 `MISC`, 1 `RESP` and 1 `TRIG` (`Status`). The same 80-row table applies to all 42 recordings.
- The `*_eeg.json` sidecars declare `EEGChannelCount` 77, `MiscChannelCount` 1 and `TriggerChannelCount` 1 (79 in total). No sidecar field counts the `RESP` row.
- No EOG, ECG or EMG channels are declared.
- Sampling frequency is 512 Hz for all recordings.
- The upstream record states that the acquisition chain downsampled the signals from 8 kHz to 512 Hz (Biosemi Decimator) before deposit. This repository does not apply any further filtering, re-referencing or channel removal.

## Participants

`participants.tsv` lists the 22 subject labels in the `participant_id` column. `participants.json` defines that column.

## Derivatives

`derivatives/neuralreport/` holds NeuralReport 0.1.0 quality-control outputs for this dataset: 42 of 42 recordings loaded, 22 subjects, 512 Hz, 80 channels per recording, bad-channel fraction 0.0625, and QC status PASSED. Those figures describe the derived report only; the raw data are unchanged.

## Licence and ethics

- Licence: CC-BY-4.0, as recorded in `dataset_description.json` (`License`). The full text is in `LICENSE`. The licence was taken from the DataCite rights of the upstream DOI.
- Ethics: `EthicsApprovals` in `dataset_description.json` records "The study protocol was approved by the Ethical Committee of the Faculty of Social and Behavioral Sciences at the University of Amsterdam."

## Citation

Please cite the original data release and associated publication listed in `SourceDatasets` and `ReferencesAndLinks` in `dataset_description.json`.

## Directory layout

- `dataset_description.json`: BIDS dataset metadata, authors, `CC-BY-4.0` licence, ethics approval, pinned `SourceDatasets` (Figshare version 3), and `Version`.
- `LICENSE`: official CC-BY-4.0 licence text.
- `README`: this file.
- `CHANGES`: revision history.
- `participants.tsv` and `participants.json`: participant table and column definitions for all 22 subjects.
- `sub-<label>/` (22 folders, `sub-1008` to `sub-1044`):
  - `sub-<label>_scans.tsv`: scan list with acquisition times (`n/a`).
  - `eeg/sub-<label>_task-oddball_run-<NN>_eeg.bdf`: the BDF recordings (42 in total).
  - `eeg/sub-<label>_task-oddball_run-<NN>_eeg.json`: EEG sidecar.
  - `eeg/sub-<label>_task-oddball_run-<NN>_channels.tsv`: channel table.
- `derivatives/neuralreport/`: NeuralReport quality-control outputs, a derivative dataset:
  - `dataset_description.json`, `README.md`, `summary.json`, `report.html`.
- `.bidsignore`: paths excluded from BIDS validation (`derivatives/`, `.nemar/`, `.github/`).
- `.gitattributes`: keeps metadata, text and derivative files in regular Git.
- `.gitignore`: ignores `.nemar/`.
- `.nemar/metadata.json`: NEMAR pipeline metadata.
- `.github/workflows/`: `bids-validation.yml`, `pr-merge.yml`, `version-check.yml` (CI).
