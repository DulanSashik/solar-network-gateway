# Solar Inverter Network Gateway

A secure 4G gateway I designed at **Alta Vision** (Sri Lanka) to monitor and curtail rooftop-solar inverters for the grid operator. It is a mixed-signal, multi-interface board with an isolated field bus, a cellular uplink and an on-board AC supply.

<p align="center"><img src="docs/images/gateway_3d_top.png" width="640" alt="3D view of the assembled solar inverter network gateway board"><br>
<sub>3D view of the assembled 4-layer gateway board: the MCU module in the centre, the LTE modem slot at the top, and the AC input, digital I/O and RS-485 terminals along the bottom edge.</sub></p>

**Status:** 4-layer PCB designed.

## Background

Sri Lanka has thousands of large rooftop solar plants with no standard way for the grid operator to see or control them. During low demand, reverse power flow has forced whole feeders off. I designed this field device for a national tender to equip those plants.

## What it does

Each gateway polls the plant's inverters over an isolated RS-485 Modbus bus and publishes their telemetry over a private 4G network. In the other direction, it applies power limits sent from the control centre. If it loses contact, it returns the inverters to full output, logs locally and backfills the data once the link returns.

```mermaid
flowchart LR
    INV["PV inverters"] <-->|"isolated RS-485<br/>Modbus"| GW
    GW["<b>Gateway</b><br/>MCU · secure element<br/>data logger · clock"]
    GW <-->|"4G LTE, private network<br/>encrypted MQTT (TLS)"| HES["Control centre"]
```

## Hardware highlights (4-layer)

- **Main blocks:** a Wi-Fi/BLE MCU and an LTE modem.
- **Field bus:** reinforced-isolated RS-485 for a full bus of inverters.
- **Security:** a hardware secure element holds the encryption keys, for mutually authenticated TLS, secure boot and signed firmware updates.
- **Data logging:** power-fail-safe local logging with a real-time clock.
- **Power and environment:** universal AC input with surge and EMI protection, industrial temperature range, in a sealed wall-mount enclosure.

<p align="center"><img src="docs/images/gateway_bare_board.png" width="820" alt="Solar inverter network gateway, bare board top and bottom"><br>
<sub>Top and bottom of the 4-layer gateway board, rendered from the manufacturing files with the copper layers left out (no routing shown).</sub></p>

---

**Tools:** Altium Designer with Git version control
