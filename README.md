# HP 4192A LF Impedance Analyzer — original LabVIEW libraries

LabVIEW measurement applications for the Hewlett-Packard 4192A low-frequency impedance analyzer, for automated capacitance characterization of electrical and semiconductor devices.

## Measurement libraries

- [CF Impedance Analyser.llb](CF%20Impedance%20Analyser.llb): capacitance versus frequency at successive DC biases.
- [CV Impedance Analyser.llb](CV%20Impedance%20Analyser.llb): capacitance versus voltage, including forward and reverse bias sweeps.
- [C-Time Impedance Analyser.llb](C-Time%20Impedance%20Analyser.llb): capacitance versus time.
- [Instrument manual](04192-90011_Impedance_Analyzer_manual.pdf).

Open the LLBs in a compatible LabVIEW installation with suitable GPIB interface and instrument communication drivers. The current C–F and C–V libraries include LabVIEW 10.0 and older VIs. C-Time is from the LabVIEW 6.0 era. Runtime and hardware compatibility have not been verified.

## Recovering earlier libraries

These original LLBs preserve their native library metadata. The following pinned revisions provide the complete original containers:

| Original library | Members | Original commit | SHA-256 |
| --- | ---: | --- | --- |
| Earlier C–F | 12 | [c94e876](https://github.com/OE-FET/HP-4192A-LF-Impedance-Analyzer/blob/c94e87641d58a1de6120e87c5994bff4e588e334/CF%20Impedance%20Analyser.llb) | `43f9145c76d09fa84759346107a9913040970f60a9de2fecd4a5b5e1b30b9ba2` |
| Earlier C–V | 8 | [3b27e03](https://github.com/OE-FET/HP-4192A-LF-Impedance-Analyzer/blob/3b27e03bc785a641f674c02df503a1d2c9be35b7/CV%20Impedance%20Analyser.llb) | `24008ef85bd90dff4b58b785a38bf43e41da5089e6fea1c6aa1a950c9e9cc60d` |
| Later C–F | 12 | [469bb11](https://github.com/OE-FET/HP-4192A-LF-Impedance-Analyzer/blob/469bb113986d2f2c20bdf3caffba161606c81161/CF%20Impedance%20Analyser.llb) | `f73031bd558889a6dabf4b84554b25436c4aa9b3e5dfb1dbc03ca00b53becf68` |
| Later C–V | 9 | [469bb11](https://github.com/OE-FET/HP-4192A-LF-Impedance-Analyzer/blob/469bb113986d2f2c20bdf3caffba161606c81161/CV%20Impedance%20Analyser.llb) | `03823b4ba3c33c99e26659f99d4122c85737d7d40d0161681e65339e1a42a8d1` |
| C-Time | 24 | [469bb11](https://github.com/OE-FET/HP-4192A-LF-Impedance-Analyzer/blob/469bb113986d2f2c20bdf3caffba161606c81161/C-Time%20Impedance%20Analyser.llb) | `514669fbb1bb636cab04ae7303fe35f8c1c1b8c60118fde1dd9b9e7a269ac848` |

For example, to recover the original C-Time library locally:

```sh
git show '469bb113986d2f2c20bdf3caffba161606c81161:C-Time Impedance Analyser.llb' > 'C-Time Impedance Analyser.llb'
```

The SHA-256 values allow exact verification. For the consolidated individual measurement VIs, use [master](https://github.com/OE-FET/HP-4192A-LF-Impedance-Analyzer/tree/master). Do not merge this historical branch into it.

## Acknowledgments

- **Mark Harrison** — original C–F and C–V measurement programs.
- **Peter Brown** — modifications to the original C–V program.
- **Yvonne Deng** — subsequent C–F and C–V implementations.
- **Stuart Higgins** — later C–V edits.

Credits are based on embedded documentation and the edited C–V filename; C-Time authorship is unknown.
