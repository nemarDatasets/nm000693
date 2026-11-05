# Review packet: figshare_34810179

- cid: figshare:34810179 | family: snirf | census format: snirf | device: unknown | licence: CC-BY-4.0 | census hours 13.6 | census participants 57
- BIDS tree: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/work/figshare_34810179/bids
- converter snapshot: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/f39c2bb7ec/scripts/fnirs_bids (commit f39c2bb7ec)
- dataset config: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/f39c2bb7ec/scripts/fnirs_bids/configs/figshare_34810179.json

## Gate report
```json
{
 "id": "figshare_34810179",
 "validator": {
  "rc": 0,
  "errors": 0,
  "warnings": 4084,
  "codes": {
   "warning:SIDECAR_KEY_RECOMMENDED": 3570,
   "warning:JSON_KEY_RECOMMENDED": 514
  },
  "schema": "1.2.7",
  "validator": null
 },
 "roundtrip": {
  "n": 170,
  "ok": 170,
  "data_exact": 170,
  "n_times_ok": 170,
  "time_equal": 170,
  "mne_ok": 170
 },
 "events": {
  "expected": 1365,
  "tsv": 1365,
  "src_stim_rows": 2721,
  "duplicate_rows": 1356,
  "placeholder_rows": 0,
  "from_source_events_tsv": 0
 },
 "warnings": [],
 "privacy": {
  "n_files": 802,
  "findings": 0,
  "kinds": {},
  "tokens_checked": 0
 },
 "files": 802,
 "bytes": 798436557,
 "subjects": 57,
 "hours": 13.595,
 "verdict": "GATE_OK",
 "reasons": []
}
```
## Conversion report summary
- selected format snirf; formats seen {'snirf': 171, 'duplicates_by_fingerprint': 1, 'added_from_listing': 0, 'listing_copies': 1}; selected 170; ok 170; fail 0; subjects 57 (census measured 57); hours 13.595; subject rules {'auto:census': 170}
- errors: 0
- first and last recordings (of 170):
  - {"bids": "sub-301/nirs/sub-301_task-1B_nirs.snirf", "n_times_src": 7430, "n_times_out": 7430, "n_ch_src": 42, "data_exact": true, "time_equal": true, "events_src": 16, "events_tsv": 8, "events_from": "snirf_stim", "fs": 25.0, "duration_s": 297.2, "pos_dim": 2, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 4, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 42}}
  - {"bids": "sub-301/nirs/sub-301_task-2B_nirs.snirf", "n_times_src": 7290, "n_times_out": 7290, "n_ch_src": 42, "data_exact": true, "time_equal": true, "events_src": 16, "events_tsv": 8, "events_from": "snirf_stim", "fs": 25.0, "duration_s": 291.6, "pos_dim": 2, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 4, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 42}}
  - {"bids": "sub-301/nirs/sub-301_task-3B_nirs.snirf", "n_times_src": 7322, "n_times_out": 7322, "n_ch_src": 42, "data_exact": true, "time_equal": true, "events_src": 16, "events_tsv": 8, "events_from": "snirf_stim", "fs": 25.0, "duration_s": 292.88, "pos_dim": 2, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 4, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 42}}
  - {"bids": "sub-368/nirs/sub-368_task-2B_nirs.snirf", "n_times_src": 7690, "n_times_out": 7690, "n_ch_src": 42, "data_exact": true, "time_equal": true, "events_src": 16, "events_tsv": 8, "events_from": "snirf_stim", "fs": 25.0, "duration_s": 307.6, "pos_dim": 2, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 4, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 42}}
  - {"bids": "sub-368/nirs/sub-368_task-3B_nirs.snirf", "n_times_src": 7551, "n_times_out": 7551, "n_ch_src": 42, "data_exact": true, "time_equal": true, "events_src": 16, "events_tsv": 8, "events_from": "snirf_stim", "fs": 25.0, "duration_s": 302.04, "pos_dim": 2, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 4, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 42}}
- aggregates over recordings: {'data_exact': 170, 'time_equal': 170, 'mne_ok': 170, 'optodes_differ_from_first_run': 2, 'pos_dim_2': 170, 'events_from_snirf_stim': 170}

## Tree (top level + first subject; tree total 802 files)
- README
- code
- dataset_description.json
- participants.json
- participants.tsv
- sub-301
- sub-302
- sub-303
- sub-304
- sub-305
- sub-306
- sub-307
- sub-308
- sub-309
- sub-310
- sub-311
- sub-312
- sub-315
- sub-316
- sub-317
- sub-318
- sub-320
- sub-321
- sub-323
- sub-325

## dataset_description.json
```
{
  "Name": "fNIRS data (.snirfs): older and young adults, 1-, 2- and 3-back",
  "BIDSVersion": "1.10.0",
  "DatasetType": "raw",
  "License": "CC-BY-4.0",
  "Authors": [
    "Claudia Gonzalez",
    "Mark Rakobowchuk"
  ],
  "ReferencesAndLinks": [
    "https://doi.org/10.6084/m9.figshare.34810179.v1",
    "https://figshare.com/articles/dataset/fNIRS_data_snirfs_/34810179"
  ],
  "GeneratedBy": [
    {
      "Name": "fnirs_bids converter (ieeg-discovery-agent, scripts/fnirs_bids)",
      "Version": "f39c2bb7ec",
      "CodeURL": "https://github.com/bruAristimunha/ieeg-discovery-agent/tree/fnirs-bids/scripts/fnirs_bids",
      "Description": "Conversion of the public release to BIDS-NIRS for a private NEMAR copy"
    }
  ],
  "SourceDatasets": [
    {
      "DOI": "doi:10.6084/m9.figshare.34810179.v1",
      "URL": "https://figshare.com/articles/dataset/fNIRS_data_snirfs_/34810179"
    }
  ],
  "HowToAcknowledge": "Please cite the original data release (see SourceDatasets)."
}

```
## participants.tsv
```
participant_id
sub-301
sub-302
sub-303
sub-304
sub-305
sub-306
sub-307
sub-308
sub-309
sub-310
sub-311
sub-312
sub-315
sub-316
sub-317
sub-318
sub-320
sub-321
sub-323
sub-325
sub-326
sub-327
sub-328
sub-329
sub-331
sub-332
sub-333
sub-334
sub-335
sub-336
sub-337
sub-338
sub-339
sub-340
sub-341
sub-342
sub-343
sub-344
sub-345
sub-346
sub-347
sub-348
sub-349
sub-350
sub-351
sub-354
sub-355
sub-356
sub-357
sub-358
sub-359
sub-361
sub-362
sub-363
sub-364
sub-365
sub-368

```
## participants.json
```
{
  "participant_id": {
    "Description": "BIDS subject label (source code kept when it is a plain code; otherwise replaced by p### to avoid identifying names)"
  }
}

```
## README
```
# fNIRS data (.snirfs): older and young adults, 1-, 2- and 3-back

Private NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). It is not for publication by this deposit; please obtain and cite the original release.

## Original description (repository metadata, shortened)

Older adult and young adult data across 1, 2 and 3 Back

## Source

- Repository: figshare (figshare:34810179)
- Dataset DOI: https://doi.org/10.6084/m9.figshare.34810179.v1
- URL: https://figshare.com/articles/dataset/fNIRS_data_snirfs_/34810179
- Creators (repository metadata): Claudia Gonzalez; Mark Rakobowchuk
- Publication year: 2026
- Licence stated by the source: CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/legalcode)

## Contents of this copy

- Recordings converted: 170 of 170 selected (snirf files in the release); subjects: 57; total duration: 13.595 h.
- fNIRS recording files found by the census, by format: {'snirf': 171, 'listing_copies': 1}. Only the snirf files were converted.
- 1 files hold the same data as another file (same signal fingerprint) and were converted once.
- Task labels 1B, 2B and 3B are the 1-, 2- and 3-back conditions named in the source files (P<code>_1B/2B/3B.snirf); each subject has one recording per load.
- Tasks (BIDS task labels): 1B, 2B, 3B.
- Wavelengths (census, nm): 762; 842.
- Signal type (census): raw CW intensity (SNIRF dataType 1).
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWAMPLITUDE': 7140}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 57 converted subjects. The release has no per-subject demographic table, so only participant_id is given.
- The repository description states that the release holds older adult and young adult data. The figshare files carry no group; the OSF copy of the same recordings (osf:jkhs8) stores them in OA (older adult) and YA (young adult) folders.
- OA folders: sub-321, 323, 325, 326, 327, 328, 329, 331, 332, 333, 334, 335, 336, 337, 338, 339, 340, 351, 354, 355, 356, 357, 358, 359, 361, 362, 363, 365, 368 (29).
- YA folders: sub-301, 302, 303, 304, 305, 306, 307, 308, 309, 310, 311, 312, 315, 316, 317, 318, 320, 341, 342, 343, 344, 345, 346, 347, 348, 349, 350, 364 (28).

## Conversion

- SNIRF files were copied object by object (signals, time, probe, stimuli and auxiliary groups unchanged). Only /nirs/metaDataTags was rewritten: SubjectID set to the BIDS label, MeasurementDate reduced to year-month-01 (or set to unknown when the tag held no date), and tags outside a technical allow-list (units, manufacturer, model, software version, measurement time of day) dropped.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 170 of 170 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Original files are not included under sourcedata/ in this copy (they keep acquisition dates and source folder names that this copy removes); they remain available from the source repository.

## Optode positions

- The source files store a flat 2-D probe layout (z = 0 or 2-D arrays only). optodes.tsv gives x, y of that layout with z n/a; these are layout coordinates, not anatomical positions.
- Census position class: (c) 2D layout only.

## Events

- 1365 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- 1356 stimulus rows repeat another row exactly (the source files carry duplicate stim groups, as Homer3 exports do); each event is listed once in events.tsv. The SNIRF files keep the source stim groups.
- Durations are the marker lengths stored in the SNIRF stim data (5 s), not the lengths of the Rest and Nback blocks.
- Condition labels found by the census: Nback; Rest.

## Known gaps

- no associated paper identified.
- sub-337: the release file for 3-back holds the same signal as the 2-back file (a re-saved copy), so it is converted once and sub-337 has no 3-back recording.
- sub-323: the 2-back and 3-back files store a different 2-D probe layout from the 1-back file; optodes.tsv shows the 1-back layout, and each SNIRF file keeps its own probe.


```
## sample sub-301/nirs/sub-301_task-1B_nirs.json
```
{
  "TaskName": "1B",
  "SamplingFrequency": 25.0,
  "NIRSChannelCount": 42,
  "NIRSSourceOptodeCount": 10,
  "NIRSDetectorOptodeCount": 8,
  "RecordingDuration": 297.2,
  "RecordingType": "continuous"
}

```
## sample sub-301/nirs/sub-301_task-1B_channels.tsv
```
name	type	source	detector	wavelength_nominal	units	status
S2_D1 762	NIRSCWAMPLITUDE	S2	D1	762.0	n/a	good
S3_D1 762	NIRSCWAMPLITUDE	S3	D1	762.0	n/a	good
S2_D3 762	NIRSCWAMPLITUDE	S2	D3	762.0	n/a	good
S3_D3 762	NIRSCWAMPLITUDE	S3	D3	762.0	n/a	good
S5_D3 762	NIRSCWAMPLITUDE	S5	D3	762.0	n/a	good
S3_D4 762	NIRSCWAMPLITUDE	S3	D4	762.0	n/a	good
S5_D4 762	NIRSCWAMPLITUDE	S5	D4	762.0	n/a	good
S7_D5 762	NIRSCWAMPLITUDE	S7	D5	762.0	n/a	good
S6_D5 762	NIRSCWAMPLITUDE	S6	D5	762.0	n/a	good
S8_D5 762	NIRSCWAMPLITUDE	S8	D5	762.0	n/a	good
S6_D6 762	NIRSCWAMPLITUDE	S6	D6	762.0	n/a	good
S8_D6 762	NIRSCWAMPLITUDE	S8	D6	762.0	n/a	good
S9_D6 762	NIRSCWAMPLITUDE	S9	D6	762.0	n/a	good
S7_D7 762	NIRSCWAMPLITUDE	S7	D7	762.0	n/a	good
S8_D7 762	NIRSCWAMPLITUDE	S8	D7	762.0	n/a	good
S10_D7 762	NIRSCWAMPLITUDE	S10	D7	762.0	n/a	good
S8_D8 762	NIRSCWAMPLITUDE	S8	D8	762.0	n/a	good
S10_D8 762	NIRSCWAMPLITUDE	S10	D8	762.0	n/a	good
S9_D8 762	NIRSCWAMPLITUDE	S9	D8	762.0	n/a	good
S1_D2 762	NIRSCWAMPLITUDE	S1	D2	762.0	n/a	good
S4_D2 762	NIRSCWAMPLITUDE	S4	D2	762.0	n/a	good
S2_D1 842	NIRSCWAMPLITUDE	S2	D1	842.0	n/a	good
S3_D1 842	NIRSCWAMPLITUDE	S3	D1	842.0	n/a	good
S2_D3 842	NIRSCWAMPLITUDE	S2	D3	842.0	n/a	good
S3_D3 842	NIRSCWAMPLITUDE	S3	D3	842.0	n/a	good
S5_D3 842	NIRSCWAMPLITUDE	S5	D3	842.0	n/a	good
S3_D4 842	NIRSCWAMPLITUDE	S3	D4	842.0	n/a	good
S5_D4 842	NIRSCWAMPLITUDE	S5	D4	842.0	n/a	good
S7_D5 842	NIRSCWAMPLITUDE	S7	D5	842.0	n/a	good
S6_D5 842	NIRSCWAMPLITUDE	S6	D5	842.0	n/a	good
S8_D5 842	NIRSCWAMPLITUDE	S8
```
## sample sub-301/nirs/sub-301_task-1B_events.tsv
```
onset	duration	trial_type	value
40.68	5.0	Rest	1.0
60.72	5.0	Nback	1.0
101.28	5.0	Rest	1.0
121.28	5.0	Nback	1.0
161.8	5.0	Rest	1.0
181.8	5.0	Nback	1.0
222.12	5.0	Rest	1.0
242.16	5.0	Nback	1.0

```
## sample sub-301/nirs/sub-301_optodes.tsv
```
name	type	x	y	z	template_x	template_y	template_z
S1	source	3.0	-12.0	n/a	n/a	n/a	n/a
S2	source	6.0	6.0	n/a	n/a	n/a	n/a
S3	source	3.0	3.0	n/a	n/a	n/a	n/a
S4	source	0.0	-18.0	n/a	n/a	n/a	n/a
S5	source	6.0	0.0	n/a	n/a	n/a	n/a
S6	source	0.0	-3.0	n/a	n/a	n/a	n/a
S7	source	6.0	-3.0	n/a	n/a	n/a	n/a
S8	source	3.0	-6.0	n/a	n/a	n/a	n/a
S9	source	0.0	-9.0	n/a	n/a	n/a	n/a
S10	source	6.0	-7.5	n/a	n/a	n/a	n/a
D1	detector	3.0	6.0	n/a	n/a	n/a	n/a
D2	detector	0.0	-15.0	n/a	n/a	n/a	n/a
D3	detector	6.0	3.0	n/a	n/a	n/a	n/a
D4	detector	3.0	0.0	n/a	n/a	n/a	n/a
D5	detector	3.0	-3.0	n/a	n/a	n/a	n/a
D6	detector	0.0	-6.0	n/a	n/a	n/a	n/a
D7	detector	6.0	-6.0	n/a	n/a	n/a	n/a
D8	detector	3.0	-9.0	n/a	n/a	n/a	n/a

```
## sample sub-301/nirs/sub-301_coordsystem.json
```
{
  "NIRSCoordinateSystem": "Other",
  "NIRSCoordinateUnits": "n/a",
  "NIRSCoordinateSystemDescription": "Only a flat 2-D probe layout (x, y; z absent or 0) is stored in the source file; z is n/a. These are layout coordinates, not anatomical positions, so no unit is given."
}

```
