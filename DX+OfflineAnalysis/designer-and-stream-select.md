# Designer & Streams

In **DX+ Offline Analysis**, most post-test work begins with **Manage Data**: add a recorded database (`.dxdb` or PostgreSQL) first, then set up **Streams** to pick the channels your design uses. Because **Streams** matches channels by name rather than by fixed hardware device elements, one `.dpd` design can evaluate recordings from different test runs, databases, or hardware configurations.

![Offline Inputs Palette](images/dxplus-inputs.png)
*Database group (Manage Data) and the Inputs tab with the Streams input*

---

## Working with Streams

**Streams** acts as a logical template matching database channel names inside each selected record at submission time.

### Adding and Populating Streams

1. Click **Manage Data** in the **Database** ribbon group, choose the **Database Reader** (**DXDBReader** for `.dxdb` / `.dxdb.index` files or **PostgreSQL Database Reader**), and click **Add Database**.

    ![Manage Data dialog](images/manage-data.png)
    *Manage Data — choose a Database Reader, add a database, and review available connections*

2. Drag **Streams** from the **Inputs** tab onto the Designer canvas.
3. In the **Streams** configuration panel:
    - Choose a database connection.
    - Select the desired **Domain** (`time`, `frequency`, etc.), **Units** (`volts`, `g`, `psi`, etc.), **Data Type** (`number`, etc.), and **Container** (`vector`, `point3d`, etc.).
    - Check or type the stream names your downstream DSP pipeline expects. Duplicate logical names across multi-source records are automatically deduplicated.
4. Click **Output Streams** to inspect or toggle exported channels cleanly; the element badge reflects the active stream count.

![Disabling Channels Inside a Node](images/disable-channels.png)
*Unchecking channels in a device's stream list (shown here in DX+ DAQ) — in Offline Analysis, use the element's **Output Streams** tab*

### Renaming Streams

You can freely assign custom names to the channels on **Streams** without breaking data flow. When the design runs, DX+ matches each channel to the recorded data in this order:

1. The exact recorded channel it was picked from.
2. The base channel name, ignoring the element or database source it was recorded under.
3. Your custom channel name.
4. Its position in the list of mapped database sources.

> [!CAUTION]
> **RWX Files with Streams:** Do **not** load an `.rwx` file into **Streams** — doing so is a known crash vector in Offline Analysis. Use **DXDB (`.dxdb` / `.dxdb.index`)** or **PostgreSQL** databases with **Streams**, or inspect `.rwx` files directly in **[DX+ Data Viewer](../DX+Viewer/DX+DataViewer/README.md)**.

---

## File & Database Input Components

The **Inputs** tab provides one input component:

| Component | Supported Inputs | Key Settings |
| :--- | :--- | :--- |
| **Streams** *(Primary)* | `.dxdb`, `.dxdb.index`, PostgreSQL records | Stream names, **Domain**, **Units**, **Data Type**, **Container**; records are chosen in the **Process** dialog |

---

## Building the Pipeline Graph

- Switch between **Move Element Mode** and **Connect Element Mode** in the **Tools** ribbon to drag elements and wire connections from **Streams** to downstream [processors](processors-and-outputs.md).
- Attach **Viewer** or offline writer components from **DX+ Outputs → Add Output**.
- Save designs as `.dpd` or `.json` files (**Actions → Save Design**). Dragging a `.dpd`, `.json`, or `.dxdb`/`.dxdb.index` file directly onto the Designer canvas is also supported.
