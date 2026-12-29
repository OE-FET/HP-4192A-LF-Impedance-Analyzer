# HP 4192A LF Impedance Analyzer

Legacy LabVIEW virtual instruments (VIs) for controlling the Hewlett-Packard 4192A low-frequency (LF) impedance analyzer, used for capacitance and related electrical measurements.

## Measurement applications

| Application | Entry point on `master` | Auxiliary VIs | Original main VI |
| --- | --- | ---: | --- |
| Capacitance–frequency (C–F) | [C-F/CF.vi](C-F/CF.vi) | 6 | `CF_May2012.vi` |
| Capacitance–voltage (C–V) | [C-V/CV.vi](C-V/CV.vi) | 4 | `CV_May_2012.vi` |
| Capacitance–time (C-Time) | [C-Time/Cap-vs-Time.vi](C-Time/Cap-vs-Time.vi) | 2 | `Cap-vs-Time-19.vi` |

The C–F application includes frequency sweeps at successive applied DC biases, and C–V includes forward and reverse bias sweeps at a selected frequency. C-Time measures capacitance over time. The [HP 4192A instrument manual](04192-90011_Impedance_Analyzer_manual.pdf) remains available.

## Historical VI versions and variants

The consolidated default working tree contains 15 VIs rather than the 45 members of the three later libraries. All 59 byte-distinct VI binaries from the five snapshots (65 member occurrences) are preserved in reachable Git history. Main VIs use stable filenames; the original version label is in each import commit message. Auxiliary filenames, dependencies and all VI bytes are preserved unchanged. Source date labels and version numbers guide the archival order; they are not verified original development dates, and later re-saves of older entries are explicitly identified as such.

- [C–F entrypoint history](https://github.com/OE-FET/HP-4192A-LF-Impedance-Analyzer/commits/master/C-F/CF.vi): six date-labelled LabVIEW 6/7.1-era entries and three later LabVIEW 10 versions, plus helper revisions.
- [C–V entrypoint history](https://github.com/OE-FET/HP-4192A-LF-Impedance-Analyzer/commits/master/C-V/CV.vi): four early entries and two later LabVIEW 10 copies, plus helper revisions.
- [C-Time entrypoint history](https://github.com/OE-FET/HP-4192A-LF-Impedance-Analyzer/commits/master/C-Time/Cap-vs-Time.vi): numbered versions 0–19, all saved by the same older LabVIEW writer. Embedded evidence includes filename selection at version 3, another plot label at version 7, estimated scan time and confirmation at version 13, changes in the calculation helper reference at versions 15–16, and initial-point settings at versions 18–19.
- [historical-higgins](https://github.com/OE-FET/HP-4192A-LF-Impedance-Analyzer/tree/historical-higgins): substitutes Stuart Higgins's independently edited `CV_May_2012_sgh43-edited.vi` at `C-V/CV.vi`. Its diagram and panel records differ from the unedited baseline despite the same writer version. Its annotation notes potential data overwriting during multiple sweeps; a functional fix has not been established.
- [historical-ctime-dated](https://github.com/OE-FET/HP-4192A-LF-Impedance-Analyzer/tree/historical-ctime-dated): preserves `Cap-vs-Time_03-01-22.vi` at the stable C-Time entrypoint, based on the archive commit for numbered version 6 (closest inspected binary, matching default data). The date label and true chronology are unverified.
- The unreferenced alternate helper `Calculate-CapOnlymod.vi` is preserved in its own archive commit, omitted from the default working tree because no archived main VI was found referencing it. Its distinct binary is not assumed equivalent to the selected helper.

## Compatibility and dependency relinking

These are archived legacy instrument-control programs, not validated modern LabVIEW applications. The later C–F and C–V libraries include VIs saved in LabVIEW 10.0 and unchanged older VIs; the C-Time library uses the older LabVIEW 6.0 writer. The normalized entrypoint paths do not change embedded binary names, configuration, or references. No inbound calls from the other inventoried VIs to these entrypoints were observed; auxiliary names remain unchanged.

The original C-Time `Cap-vs-Time-19.vi` link records reference `Calculate-CapOnly.vi`, `Read HP4192A Bias.vi` (in the original C–V LLB), and `SecondsTo-HH-MM-SS.vi` (including a path to the former SPA I-vs-Time LLB). Their individual files are available in `C-Time/` and `C-V/`. The later C–F entry has a reference to NI's `compatOverwrite.vi` in the LabVIEW installation. A compatible LabVIEW installation and native dependency relinking or original LLB checkout may be necessary; a mixed older/newer VI set must not be assumed to open in an older LabVIEW version. No native VI Compare, dependency relinking, runtime execution or hardware testing has been performed.

## Acknowledgments

The embedded documentation in the C–F and C–V VIs identifies the original programmers and their contributions. A later edited C–V variant also identifies Stuart Higgins by his Cambridge user ID:

- **Mark Harrison** — original measurement programs.
- **Peter Brown** — modifications to the original C–V program.
- **Yvonne Deng** — subsequent C–F and C–V implementations based on the original programs.
- **Stuart Higgins** — later C–V edits; the variant `CV_May_2012_sgh43-edited.vi` bears his Cambridge user ID (`sgh43`).

These credits apply to the documented C–F and C–V programs; authorship of the C-Time library has not been established.

## Original library containers

All five original LLB snapshots remain byte-for-byte available in existing Git history. No new LLB copies or reconstruction tool are needed because the original containers already exist in the repository. The [historical-versions branch](https://github.com/OE-FET/HP-4192A-LF-Impedance-Analyzer/tree/historical-versions) retains the earlier C–F and C–V imports and later library revisions. The original source files were read and their Git blob hashes checked against these committed trees; SHA-256 hashes are provided for exact recovery.

| Original library | Members | Original commit | SHA-256 |
| --- | ---: | --- | --- |
| Earlier C–F (Drive copy 2008-02-23) | 12 | [c94e876](https://github.com/OE-FET/HP-4192A-LF-Impedance-Analyzer/blob/c94e87641d58a1de6120e87c5994bff4e588e334/CF%20Impedance%20Analyser.llb) | `43f9145c76d09fa84759346107a9913040970f60a9de2fecd4a5b5e1b30b9ba2` |
| Earlier C–V (Drive copy 2010-09-24) | 8 | [3b27e03](https://github.com/OE-FET/HP-4192A-LF-Impedance-Analyzer/blob/3b27e03bc785a641f674c02df503a1d2c9be35b7/CV%20Impedance%20Analyser.llb) | `24008ef85bd90dff4b58b785a38bf43e41da5089e6fea1c6aa1a950c9e9cc60d` |
| Later C–F (Drive copy 2013-11-01) | 12 | [469bb11](https://github.com/OE-FET/HP-4192A-LF-Impedance-Analyzer/blob/469bb113986d2f2c20bdf3caffba161606c81161/CF%20Impedance%20Analyser.llb) | `f73031bd558889a6dabf4b84554b25436c4aa9b3e5dfb1dbc03ca00b53becf68` |
| Later C–V (Drive copy 2016-03-17) | 9 | [469bb11](https://github.com/OE-FET/HP-4192A-LF-Impedance-Analyzer/blob/469bb113986d2f2c20bdf3caffba161606c81161/CV%20Impedance%20Analyser.llb) | `03823b4ba3c33c99e26659f99d4122c85737d7d40d0161681e65339e1a42a8d1` |
| C-Time | 24 | [469bb11](https://github.com/OE-FET/HP-4192A-LF-Impedance-Analyzer/blob/469bb113986d2f2c20bdf3caffba161606c81161/C-Time%20Impedance%20Analyser.llb) | `514669fbb1bb636cab04ae7303fe35f8c1c1b8c60118fde1dd9b9e7a269ac848` |

Drive dates identify archived copies, not independently established release dates. To recover an original library with Git, for example:

```sh
git show '469bb113986d2f2c20bdf3caffba161606c81161:C-Time Impedance Analyser.llb' > 'C-Time Impedance Analyser.llb'
```

Check the SHA-256 against the table. The original container and all its native metadata are thereby recoverable, without rebuilding it from extracted files.
