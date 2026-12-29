# HP 4192A LF Impedance Analyzer

Legacy LabVIEW virtual instruments (VIs) for controlling the Hewlett-Packard 4192A low-frequency (LF) impedance analyzer, used for capacitance and related electrical measurements.

## Historical extraction snapshot

This checkout is an intermediate archival reconstruction of the original LabVIEW libraries. Individual source VI bytes are unchanged, but entrypoint filenames are normalized across successive archive imports. Commit order records the archival reconstruction and source version labels, not original author dates or a proven linear development history. This checkout may not contain a complete application set. Native VI dependencies have not been relinked or tested in LabVIEW.

Original LLBs remain available at their exact archived revisions below. The [instrument manual](04192-90011_Impedance_Analyzer_manual.pdf) is unchanged.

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
