# Strong and Weak primeability analyses

This incomplete derivative contains eight BrainVision exports from an overt object naming analysis of induced EEG power. **Do not use these exports as participant recordings or for quantitative analysis.** The original conversion lost the source variable names and axis definitions.

## Source

Adrian Gilmore (2026), *Strong and Weak primeability analyses*, Harvard Dataverse, version 1.0, [doi:10.7910/DVN/MXW0OY](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/MXW0OY). The source and this conversion use CC-BY-4.0 (see LICENSE).

The [study](https://doi.org/10.1038/s42003-026-10668-0) links to the [NamingEEGfMRI collection](https://dataverse.harvard.edu/dataverse/NamingEEGfMRI). Figure 5 describes the comparison of strongly and weakly primeable objects in the overt naming group.

## Task and scope

In `task-overtNaming`, participants named pictured objects aloud. The source analysis compares novel and repeated items in 40 participants. The source file names use SS for strongly primeable items and FW for weakly primeable items. The 56 MATLAB files cover four regions, seven frequency bands and two primeability groups. The separate behavioral effect-size table and native MATLAB files are omitted. The source contains no resting-state recordings.

The converter sorted candidate files by decreasing size, selected the largest eligible numeric array in each readable MATLAB file and retained the first eight successful exports. It assigned consecutive folder labels to arrays. The eight rows of `participants.tsv` index these folders and cannot establish individual identities or the number of people represented. Each export contains 40 rows of 3,501 values. Neither the dimensions nor file sizes establish which rows correspond to people. The precise input files, MATLAB variables, regions, bands and conditions for these eight exports remain unverified. Use the source files for analyses requiring those distinctions.

## File organization

Each `sub-*/eeg/` directory holds one exported matrix. The BrainVision header (`.vhdr`) links to the numeric file (`.eeg`) and the marker file (`.vmrk`). The marker files have no event entries. The EEG JSON sidecar describes the source acquisition and the export grid. Each `*_channels.tsv` lists the 40 matrix rows as MISC, with definitions in `task-overtNaming_channels.json`. The root `participants.json` explains the folder labels in `participants.tsv`.

## Acquisition and export

The study used a Magstim EGI 256-electrode net, Net Amps 400 amplifier, Cz reference and 1,000 Hz sampling. The authors processed the EEG and estimated induced power in cortical regions before deposition.

The export software assigned generic row names and applied a magnitude-based scaling rule. The BrainVision headers encode 250 Hz and microvolts. The converter used 250 Hz as its fallback rate and wrote microvolts regardless of the original array units. Neither the header interval nor the voltage scale establishes the physical units of the power matrices. The nominal duration in automated quality reports measures the serialized arrays only. Subject counts in those reports count export folders.

## Ethics

The [overt naming methods](https://doi.org/10.1038/s42003-026-10668-0) state

> Informed consent was obtained from all participants, and the experiment was approved by the NIH Institutional Review Board (Protocol 93-M-0170; clinical trials number NCT00001360).

## Quality report

The report in `derivatives/neuralreport/` covers six of the eight exports. Two were unavailable for this check. See the report README for the limits of these measurements.
