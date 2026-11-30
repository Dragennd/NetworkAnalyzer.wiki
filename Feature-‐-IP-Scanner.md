![IP Scanner](https://github.com/user-attachments/assets/d581fc04-838b-4777-ba98-df6271f48684)

The IP Scanner consists of two primary modes:
* Auto
* Manual

## Options
The modes listed above can be toggled by selecting them within the Options menu.

The port scan type can be defined here, with the following available settings:
* Common
  * Scans the following ports: 21, 22, 23, 25, 69, 80, 115, 156, 443, 445, 547, 3389
* Full
  * Scans all ports from 1 to 65,535
* Custom
  * Define a custom list of ports to be scanned, separated with a comma

![IP Scanner Options](https://github.com/user-attachments/assets/f8b196de-8cf9-49e1-aa94-8a1e8193ea8b)

## Auto Mode
The subnets which are scanned are determined by the active NICs on the device running the software which have IPv4 enabled.

The following IP Address types are ignored for auto mode:
* APIPA (169.254.x.x)
* localhost (127.0.0.1)
* Any IPv6

## Manual Mode
The subnets which are scanned are provided by the user.

Allowed formats (with examples):
* 172.30.1.1/24 [IP followed by CIDR notation]
* 172.30.1.1 255.255.255.0 [IP followed by Subnet Mask]
* 172.30.1.1 - 172.30.1.5 [IP range separated by a hyphen]

> [!IMPORTANT]
> Manual Mode currently only supports one set of addresses provided at a time.

## Scanning Process
In Auto Mode, once the host address is identified for a given NIC, the subnet mask is then checked to determine how many addresses to scan for on the connected subnet. This process will repeat until all NICs have been identified.

In Manual Mode, since the IPs to scan are provided by the user, the host address is not checked and the addresses to scan are assumed based on user input.

Once the range of address has been set, regardless of mode, a list of IP addresses is generated. At this point, an ICMP ping packet is sent to each address to determine if they are active. If a response is received, an API request is made to https://api.maclookup.app/ to request the manufacturer of the device's NIC via MAC address, which is obtained via ARP (note that this functionality doesn't work outside of the subnet the scanning device is connected to). The hostname is requested next via DNS. Sockets are then opened to check for open ports on the device as specified by the port scan type in the Options menu.

## Details Pane
![IP Scanner Details Pane](https://github.com/user-attachments/assets/8b3d21c0-adcc-45fe-a455-660622695ff8)


Once a scan has identified at least one target, clicking on the target will show a details pane on the right side of the window with additional info about the target.

The following info is displayed:
* IP Address of the target
* DNS name of the target
* MAC Address of the NIC owned by the target
* Manufacturer of the NIC owned by the target
* Latency for the ICMP packet sent to the target for the Alive check
* Active Ports the IP Scanner was able to establish a TCP connection with
* Available Actions based on the ports listed in the Active Ports section
  * The Ping option will always be available for targets regardless of the open ports, due to ICMP not requiring an open port to respond