# WD19DC command-line diagnostic procedures

Windows PowerShell, elevated where required. Commands below reconstruct the investigation; inventory queries are reusable equivalents, not a verbatim transcript. Do not run firmware writes or replay captured HID commands.

## Firmware inspection

~~~powershell
$fw = "$env:USERPROFILE\Downloads\DellDockFirmwarePackage_WD19_WD22_HD22_WD25_SD25_01.01.15.exe"
& $fw /h
& $fw /componentsvers
~~~

Check AC and battery recognition first. The installed utility help listed /s, /s /r, /l=<path>, /p=<password>, /componentsvers and /uod. Do not assume older switches such as /forceit, /f or /verflashexe exist. Silent update switches are not required for inspection.

## Windows device and software inventory

~~~powershell
Get-PnpDevice -PresentOnly | Where-Object {
    $_.InstanceId -match 'VID_413C&PID_B06[EF]' -or
    $_.FriendlyName -match 'WD19'
} | Format-Table Status, Class, FriendlyName, InstanceId -AutoSize

Get-PnpDevice -PresentOnly | Where-Object {
    $_.InstanceId -match 'VID_413C&PID_B06[EF]'
} | ForEach-Object {
    Get-PnpDeviceProperty -InstanceId $_.InstanceId |
        Where-Object KeyName -match 'Address|DriverInfPath|HardwareIds'
}

Get-CimInstance Win32_TemperatureProbe
Get-CimInstance -Namespace root/wmi -ClassName MSAcpi_ThermalZoneTemperature |
    Select-Object InstanceName, CurrentTemperature,
        @{Name='Celsius';Expression={$_.CurrentTemperature / 10 - 273.15}}

Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*',
    'HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*' |
    Where-Object DisplayName -match 'Dell|SupportAssist' |
    Select-Object DisplayName, DisplayVersion
~~~

Host ACPI readings are not necessarily dock sensors. Run SupportAssist quick hardware scan and inspect DDPM device information separately.

## USB capture setup

Install Wireshark with TShark, USBPcap and Npcap; reboot. USBPcap is the USB capture driver. Do not capture keyboard traffic or unrelated USB devices.

~~~powershell
$tshark = "C:\Program Files\Wireshark\tshark.exe"
$usbpcap = "C:\Program Files\USBPcap\USBPcapCMD.exe"
& $tshark -D
& $usbpcap -h
& $usbpcap
~~~

The last command lists attached devices; quit with q. In Wireshark capture options, inspect the USBPcap root hub's device tree. For this session USBPcap1, addresses 8 and 10 were the dock interfaces. Recheck addresses each session. Do not substitute PnP port number or assume a numeric TShark interface index is stable.

## Three captures

Run each command separately. For baseline wait about 30 seconds; for DDPM open its dock information panel; for SupportAssist run the quick hardware scan. Stop each capture before starting the next.

~~~powershell
& $usbpcap -d '\\.\USBPcap1' --devices 8,10 --inject-descriptors -o "$env:TEMP\WD19DC-Baseline.pcap"
& $usbpcap -d '\\.\USBPcap1' --devices 8,10 --inject-descriptors -o "$env:TEMP\WD19DC-DDPM.pcap"
& $usbpcap -d '\\.\USBPcap1' --devices 8,10 --inject-descriptors -o "$env:TEMP\WD19DC-SupportAssist.pcap"
~~~

Ctrl+C did not reliably close the process. Check for remaining processes:

~~~powershell
Get-CimInstance Win32_Process -Filter "Name='USBPcapCMD.exe'" |
    Select-Object ProcessId, CommandLine
~~~

If locked, use Resource Monitor > CPU > Associated Handles, search capture filename. Only after confirming the specific capture process, stop it using its actual PID:

~~~powershell
# Replace 12345 with verified PID, not a historical PID.
Stop-Process -Id 12345 -Force
~~~

Forced termination is a fallback and may lose buffered packets. Keep raw captures private.

## Read captures and confirm device identities

~~~powershell
$pcap = "$env:TEMP\WD19DC-SupportAssist.pcap"
Get-Item $pcap | Select-Object Name, Length
& $tshark -r $pcap -Y "usb.idVendor" -T fields -E header=y -e usb.device_address -e usb.idVendor -e usb.idProduct
& $tshark -r $pcap
& $tshark -r "$env:TEMP\WD19DC-DDPM.pcap" -Y "frame.number > 12" -T fields -E header=y -e frame.number -e usb.device_address -e usb.data_len -e usb.capdata
~~~

Injected descriptors are not live diagnostic traffic. The attempted usb.urb_status field was blank for USBPcap; do not interpret blank as success. The attempted frame.raw field was invalid. The attempted TShark capture filter "8,10" was invalid; use USBPcapCMD device filtering instead.

## Inspect and group SupportAssist reports

~~~powershell
& $tshark -r $pcap -Y "frame.number == 21 || frame.number == 24 || frame.number == 31 || frame.number == 34" -x

& $tshark -r $pcap -Y "usb.device_address == 8 && frame.len == 228" -x |
    ForEach-Object {
        if ($_ -match '^0020\s+00 00 c0 00 ((?:[0-9a-fA-F]{2} ){11}[0-9a-fA-F]{2})') {
            $Matches[1]
        }
    } | Group-Object | Sort-Object Count -Descending |
    Select-Object Count, Name
~~~

The grouping expression corrects the original Substring(19,35) extraction, which dropped the leading 4 of 40. The corrected expression is a proposed reusable equivalent, not separately executed in the original session. The observed packet layout is USBPcap-specific: report begins at decimal 36, opcode at 37, EC register at 38, I2C target at 44, write payload at 100. Verify offsets against hex output for other captures.

~~~powershell
& $tshark -r $pcap -Y "usb.device_address == 8 && frame.len == 228 && frame[44:1] == ec"
& $tshark -r $pcap -Y "usb.device_address == 8 && frame.len == 228 && frame[37:1] == c6 && frame[44:1] == ec" -x
~~~

## Inspect EC read responses

~~~powershell
foreach ($cmd in @('03','02')) {
    $frames = & $tshark -r $pcap -Y "usb.device_address == 8 && frame.len == 228 && frame[37:1] == d6 && frame[38:1] == $cmd && frame[44:1] == ec" -T fields -e frame.number
    foreach ($f in $frames) {
        $response = [int]$f + 3
        Write-Host "Request: $f | Expected response: $response"
        & $tshark -r $pcap -Y "frame.number == $response" -x
    }
}
~~~

The +3 pairing was observed in this capture only. Verify GET_REPORT response, endpoint, device and transaction sequence; interleaved traffic can invalidate this shortcut. Do not replay writes.

## Physical fan test

Disconnect host and AC, wait at least 15 seconds, restore AC and observe brief fan startup. Alternatively observe airflow during normal operation. Hold lightweight tissue near, not against, the fan vent; turn off external cooling fans temporarily to isolate dock airflow. Remove tissue afterward. Airflow indicates operation but does not quantify RPM or validate thermal regulation. A stopped fan at low temperature can be normal.

The actual repair validation was a tissue test at the rear fan vent during operation. The cold-start test was proposed, not recorded as performed.
