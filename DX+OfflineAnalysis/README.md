# DX+ Offline Analysis

**DX+ Offline Analysis** (`DX+AnalysisOffline.exe`) executes post-test signal processing and batch derivations across recorded **SQLite (`.dxdb` / `.dxdb.index`)** and **PostgreSQL** databases. Instead of processing entire datasets up front, Offline Analysis resolves multi-source records when you click **Process** and only processes the data each plot needs when it is opened or scrubbed.

![DX+ Offline Analysis Designer Workspace](images/dxplus-designer.png)
*DX+ Offline Analysis Designer canvas for building post-test processing designs*

---

## Core Architecture & Benefits

- **Reusable Logical Designs (`.dpd` / `.json`)**: Author one template graph with **Streams**, wire `Signal Math`, `FFT`, `Rev Resample`, `Order FFT`, `Mode Fit`, or `Statistics`, and apply that design across any record, event, or database archive.
- **Multi-Record & Multi-Event Filtering**: Select multiple database records and discrete events in the **Process** dialog and clamp analysis strictly to custom start/end date-time windows.
- **Per-Record Disambiguation (`Select Sources`)**: Resolve channels recorded under multiple sources (such as `RAW` and `Scaled`) or pick exact trigger/phase/math inputs per record before computation runs.
- **On-Demand Processing**: Clicking **Process** prepares the design without scanning the whole database up front. Data is read and processed only for the streams you plot or export.

---

## Licensing

- **License Entitlement**: Requires `DX+OFFLINEANALYSIS` (or `DXPLUS` / `ANY`) in **ApexLM** (`dx+offlineanalysis`, 5-second heartbeat). Downstream DSP processors and database/file adapters check out their respective `ANALYSIS` pool or file/DB feature tokens on demand. See [Installing & Licensing](../introduction/installing-and-licensing.md).

---

## In This Section

- [Designer & Streams](designer-and-stream-select.md) — adding databases with **Manage Data** and configuring **Streams**.
- [Record Selection & Multi-Match Disambiguation](record-selection-and-disambiguation.md) — the **Process** dialog, date-time clamping, the **Select Sources** dialog (sources & processor references), missing-stream warnings, and Viewer tree grouping.
- [Processors & Offline Outputs](processors-and-outputs.md) — downstream DSP workflows and offline database/file writers.
