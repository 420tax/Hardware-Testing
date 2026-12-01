# Dell WD19DC — fan replacement, diagnostics and recommissioning

**Test date:** 2026-12-01  
**Host:** Dell Precision 7540, Windows 11  
**Disposition:** Repaired; basic operation and fan airflow observed; long-duration thermal validation pending.

## Background and repair

This was a failed docking station, not a new-device benchmark. The internal fan was replaced before recommissioning. The objective was to establish whether the dock could be returned to service and whether the replacement fan operated. The original failure mechanism, replacement part number and disassembly details were not independently documented; do not infer that fan failure was conclusively the sole cause.

## Manufacturer documentation

Dell Docking Station WD19 Dual Cable User Guide, November 2024, Rev A04, file wd19-dc-userguide-en-us.pdf, pp. 24–25 and 30 (Table 13). See [Dell WD19DC documentation](https://www.dell.com/support/home/en-us/product-support/product/dell-wd19dc-dock/docs).

The dock uses a 240 W adapter and supports up to 210 W delivery to compatible dual-cable Precision 7000 systems. Operating ambient range: 0–35 °C. The fan is temperature controlled and briefly runs when AC is first connected. It may continue after host disconnection if warm. A stopped fan at idle is not necessarily a fault.

| State | Nominal RPM |
|---|---:|
| Off | 0 |
| Minimum | 1900 |
| Low | 2200 |
| Medium | 2900 |
| Medium-high | 3200 |
| High | 3600 |

These are manufacturer specifications, not measured speeds. For thermal shutdown, Dell instructs disconnecting host USB-C and dock power, waiting 15 seconds and restoring dock power after correcting the thermal condition.

## Software and tools

- Dell Dock Firmware Package WD19/WD22/HD22/WD25/SD25 01.01.15 (utility 5.0.13; Dell version 01.01.15.01).
- Dell SupportAssist 5.2.7.3508.
- Dell Display and Peripheral Manager (DDPM), updated from 2.1.2.13 to 2.4.0.17; Dell Peripheral Core 2.1.2.93; Dell Core Services 1.12.12.0; Dell Power Manager Service 3.18.0.
- Elevated Windows PowerShell, PnP, CIM/WMI, Resource Monitor.
- [Wireshark](https://www.wireshark.org/), TShark (CLI), [USBPcap](https://desowin.org/usbpcap/) (USB capture driver and USBPcapCMD), [Npcap](https://npcap.com/) (installed with Wireshark; not the USB capture driver). Rebooted after installation.

## Firmware and Windows diagnostics

The firmware utility initially reported that AC and battery must be plugged in. This was resolved before version inspection; exact remediation was not recorded. The utility subsequently recognized AC and 100% battery. Installed and bundled versions matched:

| Component | Installed / available |
|---|---|
| Dock package | 01.01.03.01 |
| EC | 01.01.00.16 |
| MST | 05.07.08 |
| Gen1 hub | 01.25 |
| Gen2 hub | 01.66 |

No flash was needed relative to the downloaded package; this is not a claim that no newer package exists. All 22 enumerated PnP devices reported OK. SupportAssist quick scan passed and recognized the WD19DC. DDPM recognized USB-C DP1.4, firmware and 240 W adapter. Both host connector LEDs were illuminated. Neither application exposed usable fan RPM or temperature. WMI returned four temperature probes with blank CurrentReading; an ACPI thermal zone reading of 25.05 °C could not be attributed to the dock. Dell Command Monitor and Command Update were not found in the installed software inventory.

## USB protocol investigation

Dell vendor ID 413C; management interfaces B06E and B06F. B06E exposed a composite device, vendor HID and WinUSB billboard interface; B06F exposed vendor HID. The actual USB bus addresses were 8 (B06E) and 10 (B06F) on USBPcap1 for this session, distinct from the PnP physical port address 5. USBPcap2 carried SuperSpeed devices. Addresses can change after reconnection.

| Capture | Bytes | Observation |
|---|---:|---|
| Baseline | 713 | 12 injected descriptors; no live payload observed |
| DDPM | 1785 | 36 frames including 12 descriptors; SET_IDLE and interrupt transactions, no substantive report payload |
| SupportAssist | 889877 | Extensive SET_REPORT / GET_REPORT traffic |

The capture process retained file handles after Ctrl+C; Resource Monitor identified the remaining process, which was stopped. Forced termination may lose buffered data, so these are observations from retained captures, not proof of exhaustive traffic. DDPM may use cached data or another service.

SupportAssist outgoing 228-byte HID reports grouped into nine headers:

| I2C target | Opcode | Register | Length | Count |
|---|---|---|---:|---:|
| 72 | C6 | 00 | 4 | 655 |
| 72 | D6 | 00 | 4 | 655 |
| 72 | C6 | 00 | 8 | 524 |
| 72 | C6 | 00 | 16 | 393 |
| 72 | C6 | 00 | 25 | 131 |
| EC | D6 | 05 | 2 | 23 |
| EC | D6 | 03 | 104 | 7 |
| EC | C6 | 00 | 4 | 4 |
| EC | D6 | 02 | 184 | 1 |

Total 2393 reports: 2358 (98.54%) addressed to the Synaptics MST subsystem (0x72), 35 (1.46%) to the EC (0xEC). These are report counts, not independent diagnostic tests. C6/D6 correspond to I2C write/read. A HID SET_REPORT can carry a read request; it is not necessarily a device-state write.

EC command identification, cross-checked against fwupd:
- 0x05 GET_DOCK_TYPE: 23 requests; sample response starts 03 01 04.
- 0x03 GET_DOCK_DATA: seven identical HID payloads, containing configuration, 240 W adapter, firmware package, serial fields, service tag and WD19DC model. Response length byte 0x67 = 103; requested length includes this byte.
- 0x0A MODIFY_LOCK: four identical write payloads 0A 02 09 01 at packet offset 0x64. Exact parameter semantics were not established. Not replayed.
- 0x02 GET_DOCK_INFO: one request, frame 63, response frame 66. Length byte 0xB7 = 183; component inventory corroborated EC, hub and MST firmware versions above.

Representative read header at packet offset 0x24: 40 D6 05 00 00 00 02 00 EC 01 80 00. EC address 0xEC, register address length 1, speed setting consistent with 250 kHz. Public data structure definitions do not expose explicit thermal or RPM fields. No fan-specific operation was identified in this capture. SupportAssist passing is not evidence that it tested the fan. No custom HID commands were sent, no firmware was modified and no firmware was decompiled.

## Research resources

- [fwupd Dell dock plugin](https://github.com/fwupd/fwupd/tree/main/plugins/dell-dock) — public Dell-authored EC and HID transport implementation.
- [EC source](https://github.com/fwupd/fwupd/blob/main/plugins/dell-dock/fu-dell-dock-ec.c) — EC command IDs, response length and component decoding.
- [Packed structures](https://github.com/fwupd/fwupd/blob/main/plugins/dell-dock/fu-dell-dock.rs) — dock data and component inventory fields.
- [wd19-split](https://github.com/kksimp/wd19-split) — independent MST display-controller research; not a fan telemetry solution.
- [Linux Dell SMM hwmon](https://docs.kernel.org/hwmon/dell-smm-hwmon.html) — potential host fan telemetry research lead, applicability to this USB dock unverified.
- [Wireshark USB capture setup](https://wiki.wireshark.org/CaptureSetup/USB), [TShark manual](https://www.wireshark.org/docs/man-pages/tshark.html).

## Physical validation and placement

The decisive practical test was placing a lightweight tissue near the rear fan vent (initially described as the exhaust port). Detectable airflow was observed, supporting replacement fan operation. Airflow direction was subsequently questioned and was not conclusively established. Keep tissue clear of the opening and remove it after testing.

The dock was positioned horizontally alongside the laptop's upward-blowing cooling pedestal to explore supplemental airflow. Keep vents clear, avoid hot laptop exhaust and leave clearance between devices. Elevation on rubber feet was suggested, not confirmed implemented. Supplemental cooling benefit was not measured.

## Conclusions

| Test | Result |
|---|---|
| Firmware consistency | Pass |
| PnP status | Pass |
| SupportAssist scan | Pass |
| DDPM recognition and adapter | Pass |
| EC communications | Confirmed |
| Replacement fan airflow | Observed |
| Live RPM and internal temperature | Not obtained |
| Automatic fan regulation | Unverified |
| Sustained thermal stability | Pending |

The repaired dock was functioning in the tested configuration. Return to normal use with observation for excessive heat, abnormal noise or intermittent connectivity. Do not equate enumeration with exhaustive port testing or airflow with measured RPM. Further firmware reverse engineering was deferred because it was disproportionate to the repair objective.

See [command-line procedures](COMMAND-LINE.md) for reproduction. Public documentation omits unit-specific service tag, serials, local user paths, raw captures and workstation screenshots.
