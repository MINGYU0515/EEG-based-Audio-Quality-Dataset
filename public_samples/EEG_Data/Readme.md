# EEG Data

## Public EEG Subset

EEG data from five participants are available through Google Drive.

[Download the public EEG subset](https://drive.google.com/drive/folders/1G6Pja5qrqvSV7vGtYgRudm7ubKKaulya?usp=sharing)

EEG was sampled at 1,000 Hz. Each 8-second epoch contains 8,000 samples and is aligned to the onset of the corresponding audio stimulus. The clean reference segment is presented during the first 4 seconds, followed by the AAC-distorted segment from 4 to 8 seconds.

## Accompanying Files

### `locs_neuracle.mat`

Contains the EEG channel names and electrode locations for the Neuracle recording montage.

### `stimuli.csv`

Contains one row per audio stimulus.

| Column | Description |
|---|---|
| `Audio_id` | Numeric identifier of the corresponding audio stimulus in [`Audio_Data`](../Audio_Data/). |
| `distortion_level` | Experimental distortion level of the stimulus, from Level 1 to Level 5. |
| `content_id` | Identifier of the source audio content. The five distortion levels of the same source share this ID. |
| `MOS` | Mean opinion score for the stimulus, calculated by averaging participant ratings on a five-point scale. Higher scores indicate better perceived audio quality. |

### `trial.csv`

Contains one row per EEG trial.

| Column | Description |
|---|---|
| `trial_id` | Unique identifier for the EEG trial. |
| `subject_id` | Identifier of the participant who completed the trial. |
| `audio_id` | Identifier of the audio stimulus presented during the trial. |
| `epoch_index` | One-based index of the epoch within the corresponding participant’s EEG data. |

To match an EEG trial to its audio stimulus, use `subject_id` and `epoch_index` to locate the EEG epoch, then match `audio_id` in `trial.csv` to `Audio_id` in `stimuli.csv`.

## Access to the Remaining EEG Data

To request EEG data from the remaining participants, email [mingyuli@mails.cuc.edu.cn](mailto:mingyuli@mails.cuc.edu.cn). Access is subject to approval and a signed Data Use Agreement (DUA).

The audio and EEG data are available for non-commercial use only.
