# StarTech SDOCK2U33RE — USB bridge diagnostics

Investigation date: 2026-12-30–31 (America/New_York)  
Status: **Native IronWolf extended SMART passed; USB workaround retained on reconnection; external drive provisioned as GPT/LUKS/XFS on Jan 2; initial representative write completed; checksum/readback and recovery validation pending.**

## Device and scope

Portable, externally powered, two-bay SATA duplicator/dock moved between computers. Used in normal PC/docking mode, not standalone cloning mode, for the investigation.

| Field | Value |
|---|---|
| Product | StarTech.com SDOCK2U33RE USB 3.0/eSATA 1:1 SATA Duplicator Dock with UASP |
| Chipset | JMicron JMS562 per StarTech's model-specific specifications; generic JMS56x USB descriptor; USB ID alone is not definitive |
| USB VID:PID | 152d:9561 |
| USB bcdDevice | 62.07 (0x6207) |
| bcdUSB | 3.00 |
| USB serial descriptor | 00000000000000000000 |
| Reported ATA firmware (through bridge) | 13501070 on both test drives; not their verified native firmware |
| Host | NUMBERS-UNRAID, Dell Precision T7910, Unraid 7.3.1, Linux 6.18.33-Unraid |
| smartctl | 7.5 r5714 |
| Host connection | Rear USB 3.0, 5000 Mbit/s; USB path 4-2 at time of test |
| Power | Manufacturer specification: external 12 V / 3 A (36 W) supply |
| Other capabilities | eSATA, two SATA bays, sector-by-sector standalone cloning; manufacturer lists no hardware RAID |

Manufacturer: [product and support page](https://www.startech.com/en-us/products/sdock2u33re), [datasheet](https://media.startech.com/cms/pdfs/sdock2u33re_datasheet.pdf). Do not assume firmware images for an adjacent chipset or OEM model are compatible.

## Test devices and controls

| Device | Serial / record | Role |
|---|---|---|
| Seagate IronWolf Pro ST4000NE001-3CR101, 4 TB | WX10YD6K | New intended encrypted external array recovery backup; native SATA extended SMART self-test passed Dec 31; dock qualification pending |
| Kingston V300 SV300S37A240G, 240 GB | 50026B774A0710C3 | Spare bench/test SSD, unmounted; [2026-10-30 SATA test record](https://github.com/420tax/Hardware-Testing/blob/SSD/drives/Kingston-V300-240GB-50026B774A0710C3.md) |
| External 1 TB appdata archive | Separate JMS578-based bridge 0080:a001 | NOT a test target; temperature visible, but full SMART and I/O stability not established |
| Offline SanDisk SSDPOOL member | 153182409140 | NOT a test target; preserve pending degraded pool recovery |

The Kingston's recorded native firmware was 583ABBF0 (Kingston SSD Manager: 583ABBF0_33206); no update available at that test. SATA bench H2testw verified available file space without errors, wear indicator 100, post-test temperature 27°C, failure counters zero in the recorded export. Through the StarTech dock, both disparate drive models reported ATA/ATAPI-7 and firmware 13501070, without a usable SMART attribute table or temperature. This provides strong evidence of synthesized/limited bridge responses rather than a drive-specific SMART failure. An attribute-based PASSED message from the dock is not a reliable health determination.

## Incident and validation chronology

- Dec 30 08:36:20–Dec 31 01:18:21: one Enhanced Preclear cycle on the new IronWolf, including full pre-read, zeroing, valid preclear signature and full post-read verification. Total elapsed 16:41:19; pre-read 5:33:14; post-read 5:33:07.
- During zeroing, Dec 30 around 15:49, smartctl stalled, preclear paused and killed the stalled process; kernel recorded UAS command aborts and a successful SuperSpeed device reset at 15:49:37. A second batch of UAS aborts and successful reset occurred at 17:18:25. No final post-read verification failure was reported. Preclear completion does not prove fault-free transport or comprehensive SMART health.
- Dec 31: confirmed the bridge was at USB 3.0 speed with UAS. The writable runtime usb_storage quirks parameter appeared empty. Applied the device-specific 152d:9561:u setting, disconnected/reconnected only the unmounted dock and verified usb-storage at 5000 Mbit/s. The console reported UAS ignored for this device. No reboot, persistent boot change or USB-storage module unloading performed.
- Retested SAT (default 16-byte and 12-byte variants), legacy usbjmicron, restricted SMART query without log retrieval, chipset mailbox and diagnostic-page approach on relevant test media; results below. Both bays with Kingston showed the same limitations. Sector 33 of the Kingston was zero-filled before and after the mailbox probe. No subsequent reset was shown in the submitted excerpt; not equivalent to sustained I/O validation.
- The IronWolf was detached and taken to the bench for direct/native diagnostic work; user initiated a roughly six-hour extended self-test using Hard Disk Sentinel. Follow-up native SATA report received Dec 31 at 15:40 EST; see the baseline below.

## Diagnostic outcomes

| Procedure | Observed outcome |
|---|---|
| SAT standard/no UASP | Model, serial, capacity visible; synthetic firmware, incomplete ATA registers, no attribute table, temperature or error/self-test logs |
| SAT 12-byte (IronWolf) | Same limitations |
| Restricted SAT -H -i -c -A (Kingston) | Same limitations; no log retrieval requested |
| Legacy usbjmicron (Kingston) | No device connected (protocol error; subsequent enumeration confirmed Kingston) |
| jms56x,0 -i (Kingston only) | No JMB39x response detected; LBA 33 remained all-zero before and after; do not use force |
| Receive Diagnostic Results 0x84 (Kingston only) | Illegal Request, Invalid command operation code; no data, Error 9; no port-switch commands sent |
| Alternate physical SATA bay (Kingston) | Same firmware 13501070 and missing SMART |
| eSATA | Not tested locally; historical exact-model report also describes missing SMART over eSATA |
| Updated firmware | No manufacturer-supported update located in published documentation; no flashing attempted |
| USB-storage workaround | Driver and link speed confirmed; sustained read/write reliability not yet validated |

See [command-line record](COMMAND-LINE.md) for read-only inventory and historical tests, risks, and proposed validation.

## External research

- [2014 smartmontools developer discussion](https://sourceforge.net/p/smartmontools/mailman/smartmontools-database/thread/53E0FEDE.30505%40t-online.de/): same 152d:9561, 0x6207 revision, 13501070 ATA firmware and incomplete SAT replies on multiple drives. Developer indicated firmware correction was needed. Matching descriptors do not prove binary identity.
- [Hard Disk Sentinel forum — JMS562 / SDOCK2U33RE](https://www.hdsentinel.com/forum/viewtopic.php?t=11168): 2017 reported StarTech support response indicated no firmware update unlocking SMART; 2018 user reported the same limitation over USB and eSATA with port multiplier. These are historical reports, not a fresh vendor guarantee. Exact model manufacturer specs identify JMS562.
- [smartmontools drive database](https://github.com/smartmontools/smartmontools/blob/main/drivedb/drivedb.h): generic 152d:9561 mapping to JMS561 family and SAT; JMS562 entry for a different USB ID notes incomplete SMART on related enclosure. Device marketing/model documentation takes precedence over inference from generic VID/PID.
- [SnapRAID issue #56](https://github.com/amadvance/snapraid/issues/56): 2026 report on adjacent StarTech S3520BU33ER enclosure with identical VID/PID. Disabling UAS and omitting error/self-test log queries reportedly mitigated recurring resets. This is an adjacent-model workaround, not proof for the SDOCK2U33RE.
- [Smartmontools #466](https://github.com/smartmontools/smartmontools/issues/466): port-specific jms56x commands succeeded on an adjacent enclosure; not on this dock.
- [Smartmontools #656](https://github.com/smartmontools/smartmontools/issues/656): ongoing investigation, experimental JMS561 port-selector patch; outcomes depend on firmware. Its read-only diagnostic query was rejected here. [Experimental fork](https://github.com/Antho91/smartmontools/tree/usbjms561) not installed or executed.
- [Smartctl manual source](https://github.com/smartmontools/smartmontools/blob/main/src/smartctl.8.in): warns that jms56x mailbox operations may overwrite a sector on incompatible devices or fail to restore data if interrupted.
- [jmraidctl](https://github.com/AloisKlingler/jmraidctl): reverse-engineered controller tooling with potentially destructive commands, unvalidated here; do not run on production storage. [OpenMediaVault #901](https://github.com/openmediavault/openmediavault/issues/901) describes related identification/connection instability with another JMS562 enclosure.

## Native SATA qualification — 2026-12-31

Operator-supplied Hard Disk Sentinel Pro 6.40 report (15:40 EST), target disk only. Model ST4000NE001-3CR101, serial WX10YD6K, native firmware EN01; SATA Gen3 6 Gbps, CMR. This is distinct from the dock's synthetic firmware 13501070. Native extended self-test completed successfully at 15:34:33 EST (6 hours; estimated 372 minutes). HDS assessed health and performance at 100% and reported no problematic/weak sectors. Power-on time 30 hours; two power cycles.

| SMART attribute | Native raw baseline |
|---|---|
| 5 Reallocated sectors | 0 |
| 10 Spin retry | 0 |
| 187 Reported uncorrectable | 0 |
| 188 Command timeout | 000100010001 (normalized 100, worst 99; HDS OK) |
| 197 Current pending sectors | 0 |
| 198 Offline uncorrectable | 0 |
| 199 Ultra ATA CRC | 0 |

The nonzero manufacturer-specific command-timeout raw value is a baseline, not a decoded incident count or proof of cause. Compare after sustained transport testing. Temperature at report generation 43 °C (HDS flagged Overheat); recorded range 30–45 °C, so monitor cooling during sustained validation. Native drive health gate passes on supplied evidence, subject to continued monitoring; the detailed ATA error log was not separately reviewed. This is not qualification of the USB bridge or of backup recovery. Raw report includes unrelated workstation/device inventory and remains outside the repository.

CrystalDiskInfo 9.9.3 cross-check (Dec 31, 15:42:09 EST) identifies the same target, firmware EN01, native SATA/600 negotiated/max, 7200 RPM, 30 power-on hours, two power cycles, 43 °C and Good health. The listed 7,814,037,168 sectors are consistent with 512-byte logical sectors at the nominal 4 TB capacity; confirm actual logical/physical geometry when reconnecting to the dock. All seven baseline SMART values above match, including attribute BC (188) 000100010001. This corroborates the SMART readout using a second application on the same drive; it is not a second extended self-test. No detailed ATA error log or sustained dock test supplied. Unrelated device details omitted.

**Drive firmware check — 2026-12-31:** Seagate's [official IronWolf Pro firmware lookup](https://www.seagate.com/support/internal-hard-drives/nas-drives/ironwolf-pro/#downloads) queried for the exact target serial WX10YD6K returned no firmware updates currently available. Native firmware EN01 retained; no firmware change performed. This is separate from the StarTech bridge's limited SMART passthrough and transport validation.

**SeaTools manufacturer diagnostic — 2026-12-31:** Operator supplied SeaTools Test Results screenshot for Disk 1 (ST4000NE001-3CR101), showing Short Generic Test Started 15:52:12 EST and Passed 16:01:56 EST (9 minutes 44 seconds), green status and 4.00 TB free. Screenshot does not independently show serial; operator's immediately preceding native bench tests identified WX10YD6K. No separate SeaTools SMART Check or Short DST result supplied in this screenshot. This corroborates the prior native extended SMART result; USB transport reliability remains a separate outstanding gate.

## Reconnection and partition geometry — 2027-01-02

Operator reconnected target IronWolf WX10YD6K; Unassigned Devices and lsblk identify it as /dev/sdj for this session (not a persistent identity), USB, unmounted, 4,000,787,030,016 bytes (7,814,037,168 logical sectors). lsusb -t shows Bus 004 Port 002 Dev 006 using usb-storage at 5000M; runtime quirk parameter still 152d:9561:u. USB path-to-disk binding via sysfs/udev not separately transcribed; no post-workaround sustained I/O test yet. Temperature remains unavailable through this bridge. Bridge reports 512/512 logical/physical sector sizes and 512-byte minimum/optimal I/O, versus 512/4096 on installed same-model disk WX10YENX via SAS; do not assume the USB geometry is the native physical sector size.

Read-only fdisk -l /dev/sdj reports DOS/MBR, single type 0 (Empty) entry starting LBA 1 and ending LBA 4294967295, 2 TiB. Consistent with a preclear-style layout; not proof of an allocated filesystem or usable full-capacity partition. Full disk capacity is visible. Preserve this layout until explicitly approved external-only provisioning; intended final 4 TB backup should use GPT with suitable alignment and full-capacity encrypted filesystem. Verify identity, signatures and unused/unmounted state before any write; check compatibility with intended recovery connection and validate encryption unlock and data recovery. No partition table or filesystem was changed by this assessment.

**2027-01-02 — external backup provisioning checkpoint:** Owner explicitly approved overwriting the verified, newly precleared external IronWolf WX10YD6K only, and agreed to the proposed change of sequence: encrypted production backup and independent checksum/recovery verification will serve as representative sustained transport validation, not another full artificial preclear. Unassigned Devices Destructive Mode was already enabled; clear and format confirmations operated on /dev/sdj only. No array/pool changes. Read-only lsblk confirmed 4,000,787,030,016-byte GPT disk; partition 4,000,786,980,352 bytes, crypto_LUKS; unlocked mapper WX10YD6K 4,000,770,203,136 bytes, XFS mounted at /mnt/disks/WX10YD6K. Per-disk password was supplied locally to UD; planned separate offline recovery credential custody, manual mounting, no sharing, and removal of stored UD password after unmount/verification; these final controls are not yet verified. No backup data copied at this checkpoint. Backup/restore and transport gates remain open; SSDPOOL recovery and host stability still block destructive array migration.

## Disposition and outstanding gates

### 2027-01-02 — initial encrypted array copy completed (verification pending)

Owner copied each physical disk separately and sequentially to /mnt/disks/WX10YD6K/array-backup-20270102/disk{1,2,3}/ with guarded source/destination mount checks, rsync -aHAXSx --numeric-ids --info=progress2 --stats, and per-disk logs on the encrypted target. No source deletions or moves, no --delete. Device-level Auto Mount No, Share No, Read Only No observed. Empty XFS target reported 3.7T capacity, 72G filesystem allocation, 3.6T available, du 0 before backup. No pool data included in this array-only copy.

| Source | Start–finish EST | Regular files | Directories (including source root) | Logical bytes | Exit |
|---|---|---:|---:|---:|---:|
| disk1 | 12:09:16–13:10:18 | 841 | 112 | 867395005266 | 0 |
| disk2 | 13:13:23–13:39:22 | 17 | 18 | 310579422266 | 0 |
| disk3 | 13:46:29–14:01:41 | 69 | 18 | 120651053762 | 0 |
| Total | 12:09:16–14:01:41 | 927 | 148 | 1298625481294 | All 0 |

All regular files transferred; zero deletions reported. Logical bytes include sparse-file apparent sizes, not physical storage utilization or raw hardware throughput. Operator reported no matching errors in active filtered syslog monitor through the transfers (tail -n 0 -F /var/log/syslog with bridge path, md-independent external disk, timeout and I/O-error patterns); monitoring began during initial disk1 transfer, not an independently reviewed full timestamp-bounded log. No observed transport interruption after workaround in this interval, but verification pending. Next: safe unmount, reconnect/unlock, verify copy contents and metadata against each physical source with checksum-dry-run, reconcile any source changes while writers are quiesced, review complete relevant log interval and native SMART baseline after transport testing, validate recovery and credential custody. Never treat exit 0 alone as a verified backup or permission for destructive array operations. SSDPOOL replacement/recovery and verified host stability remain prerequisites.

**NOT validated as sole independent recovery-backup interface.** Retain as a portable cloning/general-storage appliance subject to validation. SMART limitation isolated to the bridge, not repaired; do not interpret the bridge's PASSED report as a native drive health assessment. No further speculative port-switch or raw write commands on production hardware; no cross-flashing. For complete health diagnostics use direct SATA.

1. **Native health gate passed Dec 31.** Preserve initial SMART and temperature baseline; review native final counters after the dock retest.
2. With the temporary no-UAS setting still active (verify after any reboot), test sustained writes and read-back verification on expendable verified media through the dock; specifically reproduce long-write conditions and monitor syslog for resets/aborts/command timeouts or I/O errors. A short spare SSD test alone cannot qualify a 4 TB mechanical backup.
3. If passed, decide whether to persist only this VID/PID quirk, document the boot-config backup/rollback and validate after restart; keep other USB devices unaffected. No persistence implemented as of 2026-12-31.
4. Owner-approved revised sequence Jan 2: external encryption/format complete, then create and independently verify the array backup as representative sustained I/O validation before any destructive array migration. If transport remains unreliable, use a validated alternate powered enclosure/connection rather than accepting resets.
5. SSDPOOL recovery is a separate prerequisite for destructive array encryption work; replacement drives expected Jan 11, 2027. Do not touch its offline member or existing appdata archive during dock testing.

No array encryption, SSDPOOL changes, dock firmware updates or completed post-workaround stress test are claimed here.
