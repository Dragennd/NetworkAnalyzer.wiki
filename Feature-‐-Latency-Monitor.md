![Latency Monitor](https://github.com/Dragennd/NetworkAnalyzer/blob/main/Images/latency_monitor.png)


## Basics
* The Start Button begins the session, sending ICMP packets to the targets defined either in the QuickStart card or the Preset Manager.
* The Stop Button tells the session to stop. Waits for the most recent ICMP packet to finish sending and writing its results to the database.
* The Details Button displays the Details Pane which provides additional info about the selected target. See below for appearance.
* The Clear Results Button resets the current info displayed in the Latency Monitor and displays the QuickStart Card again to allow for easily starting another session.

## Cards
* QuickStart
  * This card allows for inputting a single target to monitor.
* Overview
  * This card is displayed once a session is started and provides high level information such as the Report GUID and the duration of the session.
* User Defined Targets (Live)
  * This card displays the top-level information for the targets defined by the user and is updated in real time.
* Traceroute Targets (Live)
  * This card displays the traceroute pings, similar to a [MTR Test](https://en.wikipedia.org/wiki/MTR_(software)) allowing for full visibility into the current status of the session for each hop along the way.
* Target History
  * This card allows for reviewing of all packets sent during the session. Includes filtering options, column visibility controls and the ability to resize the card to allow for easier viewing of large quantities of data.

## Preset Manager
![Preset Manager](https://github.com/Dragennd/NetworkAnalyzer/blob/main/Images/preset_manager.png)
> [!TIP]
> Each Preset can hold many targets. Be sure to add all targets you want to monitor for a specific session to the same Preset.

> [!IMPORTANT]
> If a target is defined in the Quick Start field, Presets will be ignored. Clear the Quick Start field to utilize Presets.

## Details Pane
![Details Pane](https://github.com/Dragennd/NetworkAnalyzer/blob/main/Images/details_pane.png)
> [!IMPORTANT]
> The information displayed in the Details Pane updates via the same events that update the data cards. If the session is no longer active, the Details Pane won't update when you change your selection in the data cards.

## Filters
![Filters Pane](https://github.com/Dragennd/NetworkAnalyzer/blob/main/Images/filters_pane.png)

Allows for filtering by
* Current Latency
* Lowest Latency
* Highest Latency
* Average Latency
* Lost Packet
* Timestamp
* User-Defined Target
* Traceroute Target
