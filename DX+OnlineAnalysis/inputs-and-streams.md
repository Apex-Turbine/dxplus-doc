# Inputs & Stream Receivers

**DX+ Online Analysis** takes in live telemetry streams over the network. Drag an input from the **Inputs** tab of the **Elements** ribbon onto the Designer canvas, enter its connection settings, and click **Pull Setup** to import its stream list before wiring downstream processors.

![Online Analysis Inputs elements](images/dxplus-inputs.png)
*Inputs tab — APEX-DS and Receive*

> [!NOTE]
> In standard **DX+** installations, hardware setup for Mecalc, Pacific, HGL, Scanivalve, VTI, NI, Dewesoft, PSI 9016, and Datatel is done in **[DX+ DAQ](../DX+DAQ/README.md)**, while **DX+ Online Analysis** subscribes to the live streams DAQ (and other publishers) send. This keeps hardware setup in one place while letting multiple Online Analysis workstations subscribe to live telemetry at the same time.

---

## Stream Receivers

### Receive (DX+Net)

Subscribes to live telemetry streams published by [DX+ DAQ (`Transmit`)](../DX+DAQ/outputs/transmit.md), another **DX+ Online Analysis** instance ([Transmit output](outputs.md#transmit-dxnet)), [DXNet Bridge (OPC UA)](../Services/DXNet%20Bridge%20%28OPCUA%29/README.md), or [DXNet Bridge (PLC)](../Services/DXNet%20Bridge%20%28PLC%29/README.md).

- **Address** and **Port**: The publisher's IP address and port *(port default `27126`)*. Click **Discover** to find publishers on the local network instead; the selected one is shown under **Service**.

    > [!NOTE]
    > **DX+ DAQ**'s **Transmit** output defaults to port **`27026`**, not `27126`. To receive from DX+ DAQ, enter `27026` (or the port set in DAQ) or use **Discover**.
- **Pull Setup**: **Must be clicked** after entering or changing the address so Online Analysis reads the publisher's stream list and engineering units for downstream wiring.
- **License Feature**: `DXNET-RX`.

### APEX-DS

Subscribes to **APEX DS (`DSNet`)** servers.

- **Address**: IPv4 address of the DS host *(default `127.0.0.1`)*.
- **Port**: DS instance port *(default **Auto**, which finds the active DS server at that address)*. Click **Discover** to find DS servers on the local network instead.
- **Pull Setup**: **Required** to read the DS server's channel list.
- **License Feature**: `DS-RX`.

### Other Receivers

Other stream receivers, such as the **APEX Cyres Subscriber** for Cyres WebSocket servers, are Phoenix components. Their settings are documented with the Phoenix components — for example [Cyres Subscriber](../../Custom%20Development/Phoenix%20API/Components/Inputs/CyresSubscriber.md).

---

## Additional Input Sources *(When Enabled)*

Depending on your licensed installation, the **Inputs** tab may also include local replay, audio, simulation, or direct device elements documented in the [DX+ DAQ Devices Guide](../DX+DAQ/devices/README.md):

| Input Element | Description | Primary Settings |
| :--- | :--- | :--- |
| **APEX Data Simulator** | Synthesizes multi-channel simulated waveforms for testing designs without live hardware. | Stream count, sample rate, waveform parameters |
| **Frequency Sweep Simulator** | Generates swept-sine test signals across channels to validate FFT, Order, and filter pipelines. | Streams, sample rate, frequency step |
| **APEX RWX Device** | Replays an `.rwx` recording at `1x`, `10x`, `100x`, `1000x`, or `Max` speed *(optional Loop)*. | File path, playback speed, loop |
| **Sound Input** | Streams live audio from a host sound interface or microphone. | Audio device, sample rate |
| **Hardware Devices** | Integrated and receiver devices (Datatel, Mecalc, Pacific Instruments, HGL Dynamics, Scanivalve, VTI, National Instruments, Dewesoft, PSI 9016). | See [DX+ DAQ Devices](../DX+DAQ/devices/README.md) |
