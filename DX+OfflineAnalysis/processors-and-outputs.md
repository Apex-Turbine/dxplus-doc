# Processors & Offline Outputs

**DX+ Offline Analysis** runs the same processing engine used in live Online Analysis against recorded databases, running only the processing required when you plot or export a stream.

![Offline Process and Output Blocks](images/dxplus-processors.png)
*Process tab*

---

## Signal Processing in Offline Pipelines

All `ANY`-domain processors documented in the [DX+ Online Analysis Processors Reference](../DX+OnlineAnalysis/processors.md) work identically offline, and also handle channels recorded under more than one source:

- **Linear & Rotating Pipelines (`FFT`, `Order FFT`, `FIR`, `IIR`, `Order Filter`, `Octave Band`, `Statistics`, `Adv. DSP`, `EU Scalar`, `WSB Strain`, `Tach`, `Triggers`)**: Inherit database units, range limits, and the source each channel came from automatically through downstream stages, including grouped outputs (`Statistics`, `Octave Band`).
- **Multi-Input & Reference Processors (`Signal Math`, `FFT` Trigger Reference, `Rev Resample`, `Relative Phase`)**:
    - When upstream records contain multiple database sources (`RAW`, `Scaled`), each resolved channel choice or reference selection from **`Select Sources`** is processed separately and labelled by where it came from (e.g., `C1: RAW, C6: Scaled -> Math FFT`).
    - Trigger references on `FFT`, `Rev Resample`, and `Relative Phase` automatically read the trigger streams they need, without adding the trigger timestamps as plots of their own.
- **Modal & Solution Analysis (`Mode Fit`, `Static Fit`, `Freq Limits`)**: Evaluate FEA limits files post-test across entire records or clamped event intervals.

---

## Offline Outputs & Exports

![DX+ Outputs Dock](images/add-output.png)
*Add Output menu*

![Offline Output Components](images/dxplus-outputs.png)
*DX+ Outputs dock with a Viewer output*

Attach one or more outputs in the **DX+ Outputs** dock (note that file/database writers are filtered out of the interactive Viewer Signal Tree so only plottable streams appear for graphing):

| Offline Output | Destination / Role | Key Configuration |
| :--- | :--- | :--- |
| **Viewer** | Interactive embedded post-test Viewer | Supports all [Time-Based](../DX+Viewer/General/time-based-plots.md), [Frequency-Based](../DX+Viewer/General/frequency-based-plots.md), `Table`, 3D `Model Viewer`, and `Video` plots with **Time Sync**, playback slider, and single-step controls. |
| **SQLite** | New SQLite `.dxdb` / `.dxdb.index` database | Writes processed offline results to disk for archiving, sharing, or opening in [DX+ Data Viewer](../DX+Viewer/DX+DataViewer/README.md) and [DX+ DB Manager](../Tools/DB%20Manager/README.md). |
| **DATX Writer** | `.datx` / `.datx_index` | Exports processed streams into Dewesoft DATX containers (`Single File`, `Channels`, `Sample Rate`, or split thresholds). |
| **RWX Writer** | `.rwx` | Exports processed streams into APEX RWX binary files (streams grouped into one `.rwx` must match in sample rate or differ by a power of 2). |

---

## Interactive Offline Query & Playback

When you drag a processed stream onto a Viewer plot:

1. DX+ processes only what that plot needs and reads just the matching data from the database.
2. Playing forward reuses data already read; rewinding or jumping outside the loaded range reads the data again without holding up other plots.
3. Use **Plots → Plot Tools → Time Sync** to align sliders across time-domain plots, spectrograms, and synchronized video frames.
