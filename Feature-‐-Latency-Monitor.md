![Latency Monitor - Dark Theme](https://github.com/Dragennd/NetworkAnalyzer/blob/main/Images/latency-monitor-v1.6.0.png)

The Latency Monitor consists of two primary modes:
* User Targets
* Traceroute

These modes can be swapped between by clicking on the Switch Modes button.

***

### User Targets Mode
The user can specify up to five targets to monitor via ICMP.

### Traceroute Mode
The user can specify a target and a corresponding TTL (Time to Live). A Traceroute is then performed to obtain each hop along the way to the specified target. Once all hops have been identified, each hop is monitored via ICMP.

***

### Monitor Functionality
Specified targets (whether the five user defined in User Targets mode or the hops identified in Traceroute mode) are monitored for the following properties:
* Current Latency (also known as Round Trip Time)
* The lowest reported Latency
* The highest reported Latency
* The average of all Latencies reported
* The total amount of packets lost

### Target Status
The statuses displayed for each target are calculated as follows:
* Up - 0% to 12% packets lost
* Unstable - 13% to 50% packets lost
* Down - 51% to 100% packets lost
* No Response - (Traceroute Mode Only) Target was identified during the traceroute but didn't respond to further ICMP pings for monitoring
* None - (Traceroute Mode Only) Target was not identified during the traceroute, but the hop for the target was not the final hop of the traceroute

***

### Profile Manager (available v1.6.0+)
![Latency Monitor - Profile Manager - v1.6.0](https://github.com/Dragennd/NetworkAnalyzer/blob/main/Images/profile-manager-v1.6.0.png)

Allows for saving commonly used monitoring profiles which can be quickly loaded in for each of the monitoring modes. Click on the Manage button toggle the Profile Manager window and be able to create, edit and remove monitoring profiles. Once created, the profiles can be loaded in for their respective modes by selecting them from the dropdown menu and clicking on Load.

Note: Profiles are only displayed for the mode specified during their creation. To alter the mode a profile is set for, open the Manage window, select the profile and click on Edit.

***

### Status Bar (available v1.6.0+)
Provides a central point for monitoring the status of the current Latency Monitor session.

Data displayed includes:
* The session status
* The session mode
* The total pings sent in the session
* The total duration of the session