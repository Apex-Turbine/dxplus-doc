# Outputs & Storage Sinks

Add outputs from the **DX+ Outputs** dock along the bottom of the Designer using **Add Output**, to route any combination of raw and processed streams to live viewers, databases, files, or network subscribers at the same time.

![Adding a Viewer Output in DX+ Outputs Dock](images/add-viewer-output.png)
*A Viewer output selected — its Inputs tree (right) chooses which elements feed it*

![DX+ Outputs Dock](images/dxplus-outputs.png)
*DX+ Outputs dock with Viewer, SQLite, and Transmit outputs*

Each output appears as an icon in the dock. Select it to open its settings in the right-hand panel, where the **Inputs** tree chooses which elements and streams flow into it. You can also route an element to outputs from the **Outputs** list at the bottom of that element's settings.

---

## Live Visualization & Network Transmitters

### Viewer

Forwards selected streams to the built-in real-time **Viewer** tab.

- Check groups or individual streams in the output's **Inputs** tree.
- Unchecking a stream here hides it from the Viewer Signal Tree without stopping upstream processing or database recording.

### Transmit (DX+Net)

Publishes selected streams over the network, discoverable on the local network as `_dxnet._tcp.local`, for [DX+ Remote Viewer](../DX+Viewer/DX+RemoteViewer/README.md), [DXNet-Rx](../DX+Viewer/DX+RemoteViewer/connecting-and-streams.md#dxnet-rx-companion-viewer-windows-android), other **DX+ Online Analysis** systems, [DXNet Bridge (OPC UA)](../Services/DXNet%20Bridge%20%28OPCUA%29/README.md), or [DXNet Bridge (PLC)](../Services/DXNet%20Bridge%20%28PLC%29/README.md).

- **Port**: Filled in automatically with a free port when you add the output. Enter a fixed port if your subscribers expect one.
- **License Feature**: `DXNET-TX`.

### iDDS

Publishes formatted telemetry packets to an **iDDS** network, with a node ID *(default `ApexDX+00001`)* and a maximum transaction count *(default `20`)*. Requires `IDDS-TX`.

### Model Viewer & Model Publisher

- **Model Viewer**: Renders real-time structural/modal analysis outputs alongside 3D FEA geometry in the embedded Model tab (requires `VIRTUAL-MODELS`).
- **Model Publisher**: Broadcasts computed model analysis and solution-fit results over the network to remote model viewers.

---

## Database & Binary File Outputs

| Output | Format / Target | Key Settings |
| :--- | :--- | :--- |
| **SQLite** | `.dxdb` / `.dxdb.index` | **Database File** *(default `output.dxdb`)*, **Commit Time** (`1.00 s`), **All Data** *(checked = record continuously while recording is active; unchecked = events only)*, **Optimize** (index on close), and **File Splitting** (**Remove Indexes**, **Partition Data By** `None` / `Sources` / `Streams`, **Split Files By** `None` / `Size` / `Time` / `Event`, **Split Value**). *License: `DBMS`* |
| **PSQL Database** | PostgreSQL server | **Host** (`localhost`), **Port** (`5432`), **Username**, **Password**, **Database**, **Data Table** (`APEX_DATA`), **Insert Method** (`Standard`, `Pipeline`, `Copy`), **Connections**, **Update Rate** (`1.0 s`), **All Data**. *License: `DBMS`* |
| **APEX-H5** | `.h5` HDF5 container | **H5 File Path**, **Write Interval** (`1.0 s`), **Event Mode**. *License: `APEX-FILE-STANDARD`* |
| **DATX File Writer** | `.datx` / `.datx_index` | **Monitor Directory** (`/data/monitor`), **Event Directory** (`/data/event`), **Events Only**, **Group by Sample Rate**, **FileParts** (`Single File`, `Sample Rate`, `Channels`), **FileSplitCondition** (`None`, `Time`, `Size`, `Event`), **FileSplitValue**. *(`Single File` requires identical sample rates on all streams in the file.)* |
| **RWX File Writer** | `.rwx` | **Monitor Directory**, **Event Directory**, **Events Only**, **Group by Sample Rate**, **FileParts** (`Single File`, `Sample Rate`, `Channels`), **FileSplitCondition**, **FileSplitValue**. *(Combined streams in one `.rwx` must share a sample rate or differ by an exact power of 2.)* |

> [!NOTE]
> Database and file outputs only write telemetry while acquisition is **RECORDING** (or **EVENT REC** for outputs set to events only — **All Data** unchecked, or **Event Mode** / **Events Only** checked). Running acquisition (**Start**) without **Record** or **Event** streams live plots without writing to disk.
