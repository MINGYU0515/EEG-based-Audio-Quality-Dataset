# EEG Data

## Download the public samples

[Download the public EEG samples from Google Drive](PUBLIC_EEG_GOOGLE_DRIVE_URL)

The public subset provides preprocessed EEG epochs paired with selected stimuli in [Audio_Data](../Audio_Data/). A stimulus can be associated with multiple EEG epochs because it was presented more than once.

## EEG format and timing

EEG was recorded at 1,000 Hz. Each 8-second epoch has 8,000 samples and is aligned to the onset of the corresponding audio stimulus. The first 4 seconds contain the clean reference segment, and the AAC-distorted segment begins at 4 s. The study analyses used 59 EEG channels. When selecting channels, use the channel names and order provided with the recordings.

## Pair EEG trials with audio

Use the trial mapping table (`trail.csv`) to locate the audio and EEG for each trial. Each row represents one EEG epoch.

| Field | Description |
| --- | --- |
| `trial_id` | Unique identifier for an EEG trial. |
| `subject_id` | Identifier for the participant who completed the trial. |
| `audio_id` | Numeric identifier of the stimulus presented in the trial. For example, ID `26` corresponds to `audio_26` in [Audio_Data](../Audio_Data/). |
| `eeg_file` | Path to the EEG file that contains the trial. |
| `epoch_index` | One-based index of the trial within the EEG file. |

Select all rows with a given `audio_id` to find the available EEG epochs for that stimulus. To select the repetitions for one participant, also filter by `subject_id`.

## Data use and full dataset access

The public EEG samples and their paired audio stimuli are available for non-commercial use only. Access to the full EEG dataset is subject to approval of a signed Data Use Agreement (DUA). See the [main project README](../../README.md) for the access instructions.
