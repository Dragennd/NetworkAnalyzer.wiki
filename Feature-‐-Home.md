![image](https://github.com/Dragennd/NetworkAnalyzer/blob/main/Images/home_screen.png)

The Home screen consists of the following:
* Network Status Monitor
* Device Information
* Change Log

## Network Status Monitor
The Network Status Monitor checks the availability of IPv4, IPv6 and DNS on the current computer every five seconds and reflects the status either with a green checkmark, indicating a successful test, or a red X, indicating the connection type failed the test.

> [!TIP]
> The Status Monitor checks the respective statuses for IPv4, IPv6 and DNS every 5 seconds. Check back periodically to see if there are any outages which have been identified for the computer.

## Device Information
The following information is displayed in the various cards on the right side of the Home screen:
* Name of the current computer
* Name of the currently logged on user
* Current version of Windows installed on the computer - displays the build ID, not the feature version
* BIOS information - motherboard manufacturer and current firmware version, as read by Windows
* IPv4 IP Address of the current computer
* IPv4 Gateway Address of the current computer
* MAC Address of the current computer

## Change Log
Displays updates from the latest version. To view older change logs, view the [JSON Manifest](https://github.com/Dragennd/NetworkAnalyzer/blob/main/manifest.json) or view the commits on the [various releases](https://github.com/Dragennd/NetworkAnalyzer/releases)