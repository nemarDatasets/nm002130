[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm002130-blue)](https://doi.org/10.82901/nemar.nm002130)

# Strong and Weak primeability analyses

This EEG derivative contains six induced power time courses for each of 40 people who named pictured objects aloud. It covers three region, frequency and primeability combinations from the overt naming analysis. There are no raw scalp recordings or resting-state trials.

## Source

Adrian Gilmore (2026), *Strong and Weak primeability analyses*, Harvard Dataverse, version 1.0, [10.7910/DVN/MXW0OY](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/MXW0OY). The source and this derivative use CC-BY-4.0 (see LICENSE).

The [paper](https://doi.org/10.1038/s42003-026-10668-0) links to the [NamingEEGfMRI collection](https://dataverse.harvard.edu/dataverse/NamingEEGfMRI). Figure 5 describes the within-participant analysis of primeability and repetition.

## Scope and condition key

The source contains 56 MATLAB files and one behavioral table. Of the 48 BrainVision file sets, 40 are participant derivatives and 8 are superseded exports. The participant series come from the three files below, whose checksums match the version 1.0 inventory. The remaining 53 MATLAB files were unavailable for verification during reconstruction. The behavioral effect sizes and the restricted time windows in the `*_fdr` variables are outside this full-epoch power subset. The native MATLAB files and original participant identifiers are omitted.

| Series prefix | MATLAB file |
| --- | --- |
| FrontalAlphaFW | `src_induced_pwr_lh.FrontalCtxROI-lh_alpha_no_badch.no_emg90.no_eog.no_badRT.FW.overt.mat` |
| FusiformDeltaSS | `src_induced_pwr_lh.FusiformCtxROI-lh_delta_no_badch.no_emg90.no_eog.no_badRT.SS.overt.mat` |
| dACCAlphaFW | `src_induced_pwr_lh.dACC-lh_alpha_no_badch.no_emg90.no_eog.no_badRT.FW.overt.mat` |

The prefix identifies the region, band and primeability group. Frontal and fusiform refer to left cortex. dACC refers to the dorsal anterior cingulate region. FW means weakly primeable and SS means strongly primeable. Each prefix has two suffixes, Novel for `nov` and Repeat for `rep`. Only the three combinations listed here are available for analysis. Comparing SS with FW across these files would confound primeability with region and frequency.

## Layout and axes

The `task-overtNaming` label denotes naming a picture aloud. Each source matrix has 40 participant rows and 3,501 time columns. The three `subjs` vectors contain the same 40 distinct entries in the same order. A single random permutation across all six series assigns anonymous folders. Each row of `participants.tsv` represents one person.

Each participant's `eeg/` folder contains a BrainVision header, binary data and an empty marker file, plus an EEG JSON sidecar and a channel table. The 6 MISC channels store trial averages. The sidecar gives the source file and variable for every channel. The source `t` vector runs from −0.500 to 3.000 seconds inclusive in 0.001-second steps. Picture onset is sample 501 counting from one. These averages contain no individual trial events.

## Acquisition and processing

The researchers used a Magstim EGI 256-electrode net and Net Amps 400 amplifier with Cz reference at 1000 Hz. They estimated cortical activity, standardized time-frequency power relative to the prestimulus baseline and averaged across epochs. The export retains the 1000 Hz time grid and writes the source values as float32 with resolution 1. Unit `1` denotes dimensionless standardized power. The nominal duration in `derivatives/neuralreport/` sums the exported time grids and cannot measure experiment duration.

## Superseded exports

`derivatives/legacy/` preserves 8 earlier matrices of 40 rows each for provenance only. Their original converter indexed arrays as people and assigned a 250 Hz grid and microvolt scale without source support. None of the eight matched the six full matrices above after normalization. Their original file and variable assignments remain unresolved. Exclude them from analysis and participant counts. NeuralReport covers only the 40 reconstructed participant files.

## Ethics

The [overt naming methods](https://doi.org/10.1038/s42003-026-10668-0) state

> Informed consent was obtained from all participants, and the experiment was approved by the NIH Institutional Review Board (Protocol 93-M-0170; clinical trials number NCT00001360).
