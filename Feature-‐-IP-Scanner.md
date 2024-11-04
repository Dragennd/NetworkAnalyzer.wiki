![IP Scanner - v1.6.0](https://github.com/Dragennd/NetworkAnalyzer/blob/main/Images/ip-scanner-v1.6.0.png)

The IP Scanner consists of two primary modes:
* Auto
* Manual

These modes can be toggled by selecting them above the Subnets to Scan field.

***

### Auto Mode
The subnets which are scanned are determined by the active NICs on the device running the software which have IPv4 enabled.

The following IP Address types are ignored for auto mode:
* APIPA (169.254.x.x)
* localhost (127.0.0.1)
* Any IPv6

### Manual Mode
The subnets which are scanned are provided by the user. Only one set of addresses can be provided at a time in Manual Mode.

Allowed formats (with examples):
* 172.30.1.1/24 [IP followed by CIDR notation]
* 172.30.1.1 255.255.255.0 [IP followed by Subnet Mask]
* 172.30.1.1 - 172.30.1.5 [IP range separated by a hyphen]

***

### Scanning Process
In Auto Mode, once the host address is identified for a given NIC, the subnet mask is then checked to determine how many addresses to scan for on the connected subnet. This process will repeat until all NICs have been identified.

In Manual Mode, since the IPs to scan are provided by the user, the host address is not checked and the addresses to scan are assumed based on user input.

Once the range of address has been set, regardless of mode, a list of IP addresses is generated. At this point, an ICMP ping packet is sent to each address to determine if they are active. If a response is received, an API request is made to https://api.maclookup.app/ to request the manufacturer of the device's NIC via MAC address, which is obtained via ARP (note that this functionality doesn't work outside of the subnet the scanning device is connected to). The hostname is requested next via DNS. Sockets are then opened to check for SSH, RDP and SMB port availability on the target device.

***

### Status Bar (available v1.6.0+)
Provides information about the subnet(s) which is being scanned.

Data displayed includes:
* The session status
* The total number of IP addresses available to be scanned
* The total number of active devices found
* The total number of inactive devices found
* The total duration of the scan