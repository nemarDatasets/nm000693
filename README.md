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

## Ethics

From the study paper's Ethics statement:

> The studies involving humans were approved by Thompson Rivers University ethics board. The studies were conducted in accordance with the local legislation and institutional requirements. The participants provided their written informed consent to participate in this study.
