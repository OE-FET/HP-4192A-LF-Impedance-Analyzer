# HP 4192A LF Impedance Analyzer

Legacy LabVIEW virtual instruments (VIs) for controlling the Hewlett-Packard 4192A low-frequency (LF) impedance analyzer, used for capacitance and related electrical measurements.

## Contents

- [CF Impedance Analyser.llb](CF%20Impedance%20Analyser.llb): capacitance–frequency (C–F) measurements, including frequency sweeps at successive applied DC biases.
- [CV Impedance Analyser.llb](CV%20Impedance%20Analyser.llb): capacitance–voltage (C–V) measurements at a selected frequency, including forward and reverse bias sweeps.
- [C-Time Impedance Analyser.llb](C-Time%20Impedance%20Analyser.llb): capacitance measurements as a function of time.
- [HP 4192A manual](04192-90011_Impedance_Analyzer_manual.pdf).

The `.llb` files are LabVIEW VI libraries. The later C–F and C–V libraries include VIs saved in LabVIEW 10.0 as well as unchanged older VIs. Open them in a compatible LabVIEW installation. These are archived instrument-control programs; their operation with current LabVIEW versions and connected hardware has not been tested as part of this archive.

## Acknowledgments

The embedded documentation in the C–F and C–V VIs identifies the original programmers and their contributions. A later edited C–V variant also identifies Stuart Higgins by his Cambridge user ID:

- **Mark Harrison** — original measurement programs.
- **Peter Brown** — modifications to the original C–V program.
- **Yvonne Deng** — subsequent C–F and C–V implementations based on the original programs.
- **Stuart Higgins** — later C–V edits; the variant `CV_May_2012_sgh43-edited.vi` bears his Cambridge user ID (`sgh43`).

These credits apply to the documented C–F and C–V programs; authorship of the C-Time library has not been established.

## Historical versions

The [historical-versions branch](https://github.com/OE-FET/HP-4192A-LF-Impedance-Analyzer/tree/historical-versions) preserves older copies of the C–F and C–V libraries (Google Drive modification dates: 23 February 2008 and 24 September 2010, respectively), followed by the later copies already present in this repository (1 November 2013 and 17 March 2016, respectively). These timestamps identify archived copies, not independently established release dates.

Each imported library version is preserved byte-for-byte in its own commit, using consistent filenames. The latest versions remain at the branch tip and on `master`; the earlier Git history is unchanged. Binary inspection establishes the development lineage, but does not establish functional equivalence between the older and newer VIs.
