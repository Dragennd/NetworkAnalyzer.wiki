![image](https://github.com/user-attachments/assets/633abfd3-be53-483e-80be-1b25562e8df4)


The Home screen consists of the following:
* Network Status Monitor
* Device Information
* Network Information
* Change Log

## Network Status Monitor
The Network Status Monitor checks the availability of IPv4, IPv6 and DNS on the current computer and reflects the status either with a green checkmark, indicating a successful test, or a red X, indicating the connection type failed the test. It also displays a small graph charting out the current latency for the connection, reflecting the last 10 availability checks.

> [!TIP]
> The Status Monitor checks the respective statuses for IPv4, IPv6 and DNS every 5 seconds. Check back periodically to see if there are any outages which have been identified for the computer.

## Device Information
The following device-specific information is displayed in the "Device Info" card:
* Name of the device
* Name of the currently logged on user
* Current operating system installed on the device
* Version of the device's BIOS
* Release Date for the device's current BIOS build
* Current system uptime for the device

## Network Information
The following network-specific information is displayed in the "Network Info" card:
* IPv4 Gateways for any NICs the device has
* IPv4 Addresses for any NICs the device has
* IPv6 Addresses for any NICs the device has
* MAC Address for any NICs the device has

## Changelog
Displays updates from the latest version. To view older change logs, view the [JSON Manifest](https://github.com/Dragennd/NetworkAnalyzer/blob/main/manifest.json) or view the commits on the [various releases](https://github.com/Dragennd/NetworkAnalyzer/releases)