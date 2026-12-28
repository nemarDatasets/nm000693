[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000693-blue)](https://doi.org/10.82901/nemar.nm000693)

# fNIRS data (.snirfs): load-dependent responses in aging (n-back task)

Raw continuous-wave fNIRS measurements from 57 adults performing an n-back working-memory task. The study's final sample comprised 28 younger and 29 older adults. This BIDS-NIRS conversion contains 171 SNIRF files and **170 distinct optical time series**.

## Source

Claudia Gonzalez and Mark Rakobowchuk (2026). *fNIRS data (.snirfs)*, Figshare version 1, [10.6084/m9.figshare.34810179.v1](https://doi.org/10.6084/m9.figshare.34810179.v1).
[Versioned dataset record](https://figshare.com/articles/dataset/fNIRS_data_snirfs_/34810179/1). DataCite lists the release under CC-BY-4.0. See LICENSE for the full terms. Please cite the dataset and acknowledge the BIDS conversion.

The [study paper](https://doi.org/10.3389/fnagi.2026.1981896) links to the [Figshare collection](https://doi.org/10.6084/m9.figshare.c.8798331) containing this record.

## Scope and repeated signal

Each of the 171 source filenames has a corresponding BIDS file under a participant's nirs directory. The task labels 1B, 2B and 3B denote the 1-back, 2-back and 3-back conditions. For sub-337 the 2B and 3B files have identical optical samples. The two Figshare files have different file checksums but contain the same dataTimeSeries array. The two converted files have the same checksum. The earlier conversion log attributed the 3B file to a companion export, but that file does not supply an independent 3-back measurement. Exclude the repeated 3B file from condition comparisons.

The current tree contains no sourcedata directory, original exports, source manifests or companion MATLAB archives. The converted files retain optical intensities without resampling. Their measurement date and time are fixed placeholders (1985-01-01 and 00:00:00). Use the relative time vector for analysis. The code directory documents earlier conversion and quality checks, including the initial 170-file conversion.

## Acquisition and events

The paper describes an Artinis Medical Systems Brite system at 25 Hz. The deposited time vectors indicate 25 Hz in 166 files and 50 Hz in five. Use the per-file sampling frequency. Each file contains 42 intensity channels covering 21 source–detector pairs at two wavelengths. The 2-D optode layouts vary in scale and are unsuitable for estimating physical distances. The study reports 3 cm spacing with a 1.5 cm short-separation channel. For sub-323 the 1B layout in the optode table differs from the layouts in the 2B and 3B files. Consult each SNIRF probe group for the corresponding layout.

Each SNIRF file also holds 13 side channels (`aux1` to `aux13`), sampled at the same rate as the optical signals (25 or 50 Hz). The files give no description or unit for them, so their meaning is unknown, and they are not listed in the channel tables. In some recordings, some of them are constant.

The events tables identify working-memory blocks (Nback) and rest periods (Rest). The 5-second duration describes the stimulus marker, not the duration of the block.

## Channel quality

In `*_channels.tsv`, 50 of the 7,182 channel entries in 22 recordings (10 participants) are marked `bad`, because they are saturated for at least half of the recording. `status_description` gives the share. No recording was changed.

**Saturation.** Bright channels stop at a ceiling of about 0.95. Each recording was divided into windows of one second. A window counts as saturated if its mean is above the typical light of the recording (the median over its channels of each channel's median) and its standard deviation is below 0.01% of that mean. In 71 channels (29 recordings), at least 10% of the windows are saturated. The 50 channels where it is at least half are marked `bad` and are in bold. Check the others before computing HbO and HbR.

| Recording | Channels at the ceiling |
| --- | --- |
| sub-301_task-1B | S8_D8 842 |
| sub-303_task-3B | **S8_D8 762** |
| sub-311_task-3B | S3_D4 762, S3_D4 842 |
| sub-323_task-2B | S6_D5 842 |
| sub-323_task-3B | S6_D5 762, S6_D5 842 |
| sub-332_task-3B | **S6_D6 842** |
| sub-333_task-1B | S1_D2 762, **S4_D2 762**, **S4_D2 842**, **S6_D6 762**, **S6_D6 842** |
| sub-333_task-2B | S1_D2 762, **S4_D2 762**, **S4_D2 842**, **S6_D6 762**, **S6_D6 842** |
| sub-333_task-3B | **S4_D2 762**, **S4_D2 842**, **S6_D6 762**, **S6_D6 842** |
| sub-334_task-1B | **S3_D3 762**, **S3_D4 762**, **S8_D8 762** |
| sub-334_task-2B | **S3_D3 762**, **S3_D4 762**, S3_D4 842, S6_D6 842, S8_D6 762, S8_D6 842, **S8_D8 762** |
| sub-334_task-3B | **S3_D3 762**, **S3_D4 762**, S3_D4 842, S6_D6 842, S8_D6 762, **S8_D8 762** |
| sub-335_task-1B | **S5_D4 762** |
| sub-335_task-2B | **S5_D4 762**, **S5_D4 842**, **S8_D6 762**, S8_D6 842, **S9_D6 762**, **S9_D6 842** |
| sub-335_task-3B | **S5_D4 762**, **S5_D4 842**, **S9_D6 762**, **S9_D6 842** |
| sub-340_task-1B | **S3_D1 762**, **S3_D1 842** |
| sub-340_task-2B | S3_D1 762 |
| sub-340_task-3B | S3_D1 762 |
| sub-341_task-3B | S10_D7 842, S3_D1 762 |
| sub-342_task-1B | **S10_D7 762** |
| sub-342_task-2B | **S10_D7 762** |
| sub-351_task-2B | **S3_D1 842** |
| sub-351_task-3B | **S3_D1 842** |
| sub-356_task-1B | **S2_D1 762**, **S8_D8 762** |
| sub-356_task-2B | S2_D1 762, **S8_D8 762** |
| sub-356_task-3B | **S2_D1 762**, **S8_D8 762** |
| sub-357_task-1B | **S6_D5 762**, **S6_D5 842** |
| sub-357_task-2B | **S6_D5 762**, **S6_D5 842** |
| sub-357_task-3B | **S6_D5 762**, **S6_D5 842** |

**Weak channels.** A channel would also be marked `bad` if it were, for at least half of the recording, zero or negative, constant, or below 1% of the typical light without a visible heartbeat. No channel meets this. S1_D2 and S4_D2 at 762 nm in sub-342_task-2B are below 1% of the typical light, but a heartbeat is visible, so they stay `good`. In 212 channels, more than half of the samples repeat the one before. Six of them are at the ceiling. Nearly all of the others are dim: the stored values move in steps of 1/65535, and in these channels one step is about as large as the usual variation within one second. This alone is no reason to mark them.

**Heartbeat test.** A heartbeat is a peak in the spectrum, at the pulse frequency common to the channels (0.8 to 2 Hz, segments of 25 seconds), at least twice as high as its surroundings. The test did not work in sub-329_task-3B and sub-341_task-1B, where fewer than 80% of the channels with normal light show one; neither has a dark channel. In 80 more channels, no heartbeat is visible, but they get at least 1% of the typical light, so they are not marked. Number of channels by recording: sub-302_task-2B (1), sub-302_task-3B (1), sub-309_task-1B (1), sub-309_task-2B (1), sub-309_task-3B (1), sub-325_task-3B (3), sub-329_task-1B (2), sub-329_task-2B (5), sub-331_task-3B (3), sub-332_task-1B (1), sub-334_task-1B (5), sub-334_task-2B (3), sub-334_task-3B (5), sub-335_task-3B (1), sub-339_task-2B (2), sub-339_task-3B (2), sub-344_task-1B (5), sub-344_task-2B (4), sub-344_task-3B (3), sub-346_task-3B (2), sub-349_task-1B (7), sub-349_task-2B (1), sub-349_task-3B (1), sub-350_task-1B (5), sub-350_task-2B (4), sub-350_task-3B (4), sub-354_task-1B (2), sub-354_task-2B (2), sub-354_task-3B (2), sub-368_task-2B (1).

## Ethics

From the study paper's Ethics statement:

> The studies involving humans were approved by Thompson Rivers University ethics board. The studies were conducted in accordance with the local legislation and institutional requirements. The participants provided their written informed consent to participate in this study.
