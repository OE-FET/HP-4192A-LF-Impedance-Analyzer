# HP 4192A LF Impedance Analyzer

LabVIEW measurement applications for the Hewlett-Packard 4192A low-frequency impedance analyzer, for automated capacitance characterization of electrical and semiconductor devices.

## Measurement applications

| Measurement | Entry point | Description |
| --- | --- | --- |
| Capacitance–frequency (C–F) | [C-F/CF.vi](C-F/CF.vi) | Frequency sweeps at successive DC biases |
| Capacitance–voltage (C–V) | [C-V/CV.vi](C-V/CV.vi) | Forward and reverse DC-bias sweeps at a selected frequency |
| Capacitance–time (C-Time) | [C-Time/Cap-vs-Time.vi](C-Time/Cap-vs-Time.vi) | Capacitance as a function of time |

The [HP 4192A instrument manual](04192-90011_Impedance_Analyzer_manual.pdf) describes instrument setup and operating limits.

## Getting started

1. Use a compatible LabVIEW installation and a GPIB interface with the appropriate instrument communication support. The C–F and C–V applications contain LabVIEW 10.0 and older VIs; C-Time uses the LabVIEW 6.0-era format.
2. Open the appropriate entry point listed above. Confirm that all subVIs resolve, and configure the instrument resource, frequency, DC bias and measurement conditions.
3. Verify communication and measurement settings before running with a device connected.

C-Time uses `Calculate-CapOnly.vi`, `SecondsTo-HH-MM-SS.vi`, and `Read HP4192A Bias.vi` (the latter in `C-V`). The C–F VI may require LabVIEW's standard `compatOverwrite.vi`. These legacy binaries may need dependency relinking or opening from the original LLBs. Native LabVIEW loading, relinking and instrument operation have not been verified.

## Acknowledgments

- **Mark Harrison** — original C–F and C–V measurement programs.
- **Peter Brown** — modifications to the original C–V program.
- **Yvonne Deng** — subsequent C–F and C–V implementations.
- **Stuart Higgins** — later C–V edits.

Credits are based on embedded documentation and the edited C–V filename; C-Time authorship is unknown.

## Historical versions

The default branch contains the selected individual VIs. Earlier revisions remain in their Git histories; original LLBs are available on [historical-versions](https://github.com/OE-FET/HP-4192A-LF-Impedance-Analyzer/tree/historical-versions).

- [historical-higgins](https://github.com/OE-FET/HP-4192A-LF-Impedance-Analyzer/tree/historical-higgins): Stuart Higgins's alternative C–V program. It includes a warning about potential data overwriting during multiple sweeps; a fix has not been verified.
- [historical-ctime-dated](https://github.com/OE-FET/HP-4192A-LF-Impedance-Analyzer/tree/historical-ctime-dated): alternative historical C-Time implementation.

These are independent historical checkouts, not updates to the default branch. Do not merge them into `master`.
