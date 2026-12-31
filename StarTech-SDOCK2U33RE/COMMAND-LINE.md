# StarTech SDOCK2U33RE — command-line record and safe retest guide

Date: 2026-12-31. Device letters, SCSI generic nodes and USB bus/port identifiers below were observed during this session; they are NOT persistent identifiers. Recheck model, serial, USB path and mount status whenever reconnecting. See [diagnostic record](README.md).

## Read-only inventory and USB binding

Commands executed or equivalent inventory queries:

~~~bash
lsusb
lsusb -t
lsusb -v -d 152d:9561 2>/dev/null | grep -E 'bcdDevice|bcdUSB|iManufacturer|iProduct|iSerial'
lsblk -d -o NAME,SIZE,MODEL,SERIAL,TRAN
lsblk -o NAME,MODEL,SERIAL,SIZE,FSTYPE,MOUNTPOINTS /dev/sdj
udevadm info --query=property --name=/dev/sdj
ls -l /sys/module/usb_storage/parameters/quirks
cat /sys/module/usb_storage/parameters/quirks
~~~

Observed USB descriptors:

~~~text
bcdUSB 3.00
bcdDevice 62.07
iManufacturer 1 JMicron
iProduct 2 JMS56x Series
iSerial 5 00000000000000000000
~~~

Initial binding: USB bus 004 port 002, uas, 5000M. Replacement binding: same port, usb-storage, 5000M. USB flash on separate bus remained in usb-storage mode. Do not unload usb_storage on an Unraid server, because the boot flash uses it.

## Temporary compatibility workaround (applied)

Confirm the bridge identity and no custom entries are present; if there are existing entries, preserve them and do not blindly overwrite them. Unmount/detach only the external target via Unassigned Devices; confirm no preclear/copy job, open mount or VM use. Disconnect only the dock's USB cable. This historical command was appropriate because the existing parameter was empty:

~~~bash
echo '152d:9561:u' > /sys/module/usb_storage/parameters/quirks
cat /sys/module/usb_storage/parameters/quirks
~~~

Reconnect and verify using lsusb/lsusb -t and syslog. The kernel reported UAS ignored for this device, using usb-storage instead. Link speed remained 5000M; actual transfer throughput may differ. The value affects matching USB IDs and applies upon device reprobe. Runtime only; it expires on reboot. It does not modify drive contents. Do not run the kernel parameter as a shell command.

Potential persistent kernel boot parameter (NOT applied):

~~~text
usb-storage.quirks=152d:9561:u
~~~

Before making permanent: validate sustained I/O, inspect existing boot parameters, backup syslinux configuration, preserve existing quirks and arrange a planned reboot/rollback. Do not change the boot USB configuration during unrelated maintenance. If explicitly reversing the runtime workaround, restore the previous parameter (empty only if previously empty) with the external dock unmounted and disconnected, then reconnect; verify other devices and bindings remain unchanged.

## Standard SMART diagnostics — historical

These query commands were attempted using the verified device for the test media; /dev/sdj was observed, not a permanent device name. Use only on the intended device, unmounted and with no concurrent work when investigating transport problems.

~~~bash
smartctl -x -d sat /dev/sdj
smartctl -a -d sat,12 /dev/sdj
smartctl -a -d sat /dev/sdj
smartctl -d sat -H -i -c -A /dev/sdj
~~~

The last variant omits SMART log queries implicated in adjacent-model resets; it did not recover an attribute table here. Avoid repeated -a/-x polling through this flaky bridge during active backup writes if resets appear. Do not globally alter smartctl, smartd or Unraid polling for all system drives.

Legacy protocol test on spare Kingston only:

~~~bash
smartctl -a -d usbjmicron /dev/sdj
~~~

Result: No device connected. The bridge/disk remained enumerable afterward. Incompatible proprietary probing may reset the bridge; do not repeatedly retry or add unsupported protocol flags.

## Specialized historical experiments — do not replay routinely

A jms56x mailbox probe may write a disk sector; NOT a read-only diagnostic even when only requesting identification. It must never be used on production data or the intended recovery backup without a separately assessed safety plan. The test used only the unmounted spare Kingston 240 GB serial 50026B774A0710C3. The reported drive has 512-byte logical sectors; verify if ever using the following read-only sector inspection on other media.

~~~bash
smartctl -h | grep jms56x
lsblk -o NAME,MODEL,SERIAL,SIZE,FSTYPE,MOUNTPOINTS /dev/sdj
dd if=/dev/sdj bs=512 skip=33 count=1 status=none | hexdump -C
~~~

Sector 33 was all zeros. Historical invocation (unsuccessful; do not repeat with force):

~~~bash
smartctl -d jms56x,0 -i /dev/sdj
~~~

Result: No JMB39x response detected. A subsequent read of sector 33 returned all zeros. This demonstrates the observed sector was unchanged, not blanket proof that proprietary operations are safe. Do not interrupt a mailbox command; do not use force. See manual warning and references in README.

Read-only SCSI diagnostic check for the specific spare device:

~~~bash
ls /sys/class/block/sdj/device/scsi_generic/
command -v sg_raw
# Verified sg10 was associated with the spare Kingston in this session.
sg_raw -r 16 /dev/sg10 1c 01 84 00 10 00
~~~

Result: SCSI Illegal Request, Invalid command operation code, error 9, no data. No send-diagnostic/port switching commands issued; do not replay those from adjacent hardware reports. Relocate the expendable test SSD only with dock powered off; ensure normal docking mode, not duplication. Both bays returned firmware 13501070 with incomplete SMART.

## Log inspection and planned sustained I/O validation

Historical log review:

~~~bash
tail -n 80 /var/log/syslog | grep -Ei 'usb 4-2|sdj|reset|abort|error'
~~~

Use timestamp-bounded full log review during long tests, not only a tail sample. Inspect the external device's USB path, UAS aborts, device resets, SCSI command timeouts, I/O errors, reconnects and any filesystem errors. An unrelated offline SanDisk SSDPOOL reserved-name mount warning is NOT a dock error. Preserve diagnostic files privately and record summarized results.

Sustained transport validation pending. Direct-SATA native extended SMART test passed Dec 31, 2026; see README for baseline, including nonzero attribute 188 and cooling observations. Before any retest, confirm the drive's serial, size, USB transport and mount state without changing the device. Review native SMART/error and temperature counters again after the retest. Select the spare or intended empty IronWolf only by validated serial number and obtain permission for any destructive test. Re-check the runtime quirk, driver, 5000M link and idle/mount status. If using Unassigned Devices preclear, select a single full write/zero and post-read verification cycle (skip pre-read only if prior complete validation is documented). This ERASES selected media; do not select SSDPOOL, array members or the 1 TB existing appdata archive. Test under long-write conditions comparable to the first IronWolf preclear; monitor the full log and temperatures using native diagnostics where possible. After completion, verify preclear result and no new transport or verification errors. Stop and investigate any new reset or error. A clean short Kingston test is useful but insufficient qualification for 4 TB hardware.

For final backup use encrypted XFS or another explicitly approved format only after the qualification gates, copy all intended data with verification and preserve independent recovery access. No persistent quirk or destructive migration was performed during this troubleshooting record.
