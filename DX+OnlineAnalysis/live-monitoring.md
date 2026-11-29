# Live Submission & Monitoring

Once your Online Analysis graph is wired and outputs are enabled, submit the design to start real-time execution and monitor telemetry in the embedded **Viewer**.

![Online Analysis Viewer with DAQ Control](images/designer-viewer-split.png)
*Viewer tab with the DAQ Control ribbon*

---

## Submitting a Graph

![Submitting the Design](images/submit-design.png)
*Control group*

1. Verify every input (**Receive** or **APEX-DS**) has completed **Pull Setup** and shows a non-zero stream badge.
2. Confirm at least one output is added in **DX+ Outputs** (typically **Viewer**, plus optional **SQLite** / **PSQL Database** storage or **Transmit**).
3. Save your `.dpd` design file (**Actions → Save Design**).
4. Click **Submit Design** in the **Control** ribbon group.

### What Happens on Submit

- DX+ waits for any 3D model that is still loading, then starts the design running.
- Limit alerts and Viewer data from the previous run are cleared, so only the active design's streams and thresholds appear.
- Streams keep their own identity even when several processors produce channels with the same name.
- If the design starts, DX+ switches to the embedded **Viewer** tab, ready for acquisition. If it can't start — for example, an input can't connect or a license feature is missing — a **DX+ Online Analysis Errors** dialog lists each problem and the Designer stays open.

> [!NOTE]
> Switching back to **Designer**, changing any parameter, toggling channels, or editing connections requires clicking **Submit Design** again so the running engine receives the updated graph.

---

## Controlling Live Acquisition (`DAQ Control`)

![DAQ Control Ribbon](images/daq-control.png)
*DAQ Control ribbon tab*

The **DAQ Control** ribbon tab above the Viewer runs the submitted design: **Start** / **Stop** live processing, **Record** to your store outputs, and mark numbered **Events**. It is the same DAQ Control used in DX+ DAQ — see **[DAQ Control, Status & Limits](../DX+Viewer/General/daq-control-and-limits.md)** for every control, status, and limit indicator.

For plot layouts, cursors, and zoom shortcuts, see the **[Viewer General](../DX+Viewer/General/README.md)** pages — [Workspace & Ribbons](../DX+Viewer/General/workspace-and-ribbons.md) and [Building Plots](../DX+Viewer/General/building-plots.md).

---

## Diagnostics & Error Recovery

- **`DX+ Console` Dock**: Monitor runtime notes, network queue warnings, and receiver reconnection events.
- **Error Popups**: Component failures appear in the **DX+ Online Analysis Errors** dialog — use the arrows to page through each error. If an upstream publisher restarts, the **Receive** input (or clicking **Submit Design** again) re-synchronizes its streams.
- **License Heartbeat**: DX+ Online Analysis polls ApexLM every **5 seconds** and automatically reconciles checkouts across transient license-service restarts. If the license server becomes permanently unreachable, active acquisition halts safely with a notification.
