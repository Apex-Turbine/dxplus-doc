# Designer Workspace & Ribbon

The **Designer** view in **DX+ Online Analysis** pairs a node-graph canvas with a top ribbon, a right-hand settings panel for the selected element, and a **DX+ Outputs** dock along the bottom.

![DX+ Online Analysis Designer layout](images/designer-canvas.png)
*Designer — Elements ribbon (top), canvas (center), element settings (right), and DX+ Outputs dock (bottom)*

---

## Ribbon Bar Controls

The Designer ribbon is organized into four groups: **Elements**, **Tools**, **Actions**, and **Control**.

### 1. Elements

The **Elements** group holds the elements you drag onto the canvas, split across two tabs:

- **Inputs**: Stream receivers — **APEX-DS** and **Receive** (DX+Net). See [Inputs & Stream Receivers](inputs-and-streams.md).

    ![Inputs elements](images/dxplus-inputs.png)
    *Inputs tab*

- **Process**: DSP components — **EU Scalar**, **Time Aligner**, **WSB Strain**, **FIR**, **IIR**, **Signal Math**, **Statistics**, **Adv. DSP**, **FFT**, **Octave Band**, **Relative Phase**, **Order FFT**, **Rev Resample**, **Tach**, **Freq Limits**, and **Triggers**. See the [Signal Processors Reference](processors.md).

    ![Process elements](images/dxplus-processors-dock.png)
    *Process tab*

### 2. Tools

- **Move Element Mode**: Default canvas pointer mode for selecting, dragging, and arranging element nodes.
- **Connect Element Mode**: Draws directed data-flow connections by clicking and dragging from an upstream element (Input or Processor) to a downstream element.

![Wiring Elements in Connect Mode](images/fft-connection.png)
*Connecting a Receive input to an FFT processor*

- **Undo / Redo**: Steps backward or forward through graph edits (add, delete, move, connect, disconnect, rename, notes).
- **Delete Element**: Removes selected elements and their attached connections from the scene.
- **Clear Design**: Removes all nodes and wires from the current canvas.
- **Connection Color**: Customizes wire color for visual organization in complex designs.

### 3. Actions

- **New Design**: Clears the current graph and resets the canvas to an empty design. Prompts to save if unsaved changes exist.
- **Open Design**: Opens a saved `.dpd` or `.json` design graph file from disk (drag-and-drop onto the canvas is also supported for `.dpd` and `.json` files).
- **Save Design** / **Save Design As**: Saves the complete graph — element positions, connections, channel selections, range limits, and output configurations — to a `.dpd` (or `.json`) design file.

The **File** menu repeats these actions and adds **Close Design** and a **Recent Designs** list.

### 4. Control

![Submit Design Button](images/submit-design.png)
*Control group*

- **Submit Design**: Checks the design's licensing and component settings, connects to its inputs, and starts the design running. If the design can't start (for example, an input can't connect or a license feature is missing), an errors dialog lists the problems and the Designer stays open so you can fix them.

> [!IMPORTANT]
> **Model Loading Submit Guard:** If a 3D FEA geometry model or Campbell/ModView visualization is still loading, **Submit Design** waits and alerts you until loading finishes. Always wait for **Submit Design** to finish before clicking **Start** in **DAQ Control**.

---

## Canvas

- **Stream Count Badges**: Every placed element displays a blue badge with the number of enabled output streams leaving that element.
- **Setting Labels**: Some elements show their key settings beside the icon (for example `1024 Samples` and `Blackman-Harris` on an **FFT**).
- **Right-Click an Element**: **Notes**, **Settings**, **Select Children** (selects every element downstream of it), **Copy**, and **Delete**.
- **Right-Click Empty Canvas**: **Connect Mode**, **Move Mode**, and **Change Background Color**.
- **Enabling & Disabling Individual Streams**: Select an element and use its **Output Streams** tab to uncheck unneeded channels so they do not consume CPU, network bandwidth, or disk space downstream.

![Disabling Channels in Element Streams Panel](images/disable-channels.png)
*Unchecking channels in a device's stream list (shown here in DX+ DAQ) — in Online Analysis, use the element's **Output Streams** tab*

---

## Element Settings Panel

Selecting an element opens its settings in the panel on the right. The element's name is shown at the top — click it to rename the element. Below the name are these tabs:

- **Settings**: The element's parameters (for example the address of a **Receive** input or the block size of an **FFT**).
- **Output Streams**: Inspect or toggle individual output channels, check their units (`domain : unit`), and verify stream names.
- **Range Limits**: Configure per-stream `Min Value`, `Max Value`, warning `%`, and alert `%` thresholds evaluated in real time and shown in the Viewer.
- **Notes**: Add documentation notes to the element.
- **Help**: Built-in help for the element.

At the bottom of the panel, **Outputs** lists every output in the design (grouped as **Store Outputs**, **Stream Outputs**, and **Viewer Outputs**). Tick or untick an output to choose whether this element's streams are sent to it.

---

## DX+ Outputs Dock

![DX+ Outputs Dock](images/add-output.png)
*Add Output menu*

Click **Add Output** in the **DX+ Outputs** dock along the bottom to add an output. The menu is grouped into:

- **Stores**: **PSQL Database** and **SQLite**.
- **Streams**: **Transmit** (DX+Net) and **iDDS**.
- **Viewers**: **Viewer**.

Each output appears as an icon in the dock; select it to open its settings in the right-hand panel, where the **Inputs** tree chooses which elements and streams flow into it. **Remove** deletes the selected output and **Clear** removes them all. See [Outputs & Storage Sinks](outputs.md).

---

## `DX+ Console` Dock

Displays timestamped runtime logs and detailed component setup and execution errors, helping verify network discovery, sample-rate mismatches, or buffer warnings during live operation.
