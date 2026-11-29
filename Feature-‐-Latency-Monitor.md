![Latency Monitor](https://github.com/user-attachments/assets/a4904d53-ad50-4c07-b97b-d4e451258dd9)

# Live Viewer
## Basics
* The Start Button begins the session, sending ICMP packets to the targets defined either in the QuickStart card or the Preset Manager.
* The Stop Button tells the session to stop. Waits for the most recent ICMP packet to finish sending and writing its results to the database.
* The Details Button displays the Details Pane which provides additional info about the selected target. See below for appearance.
* The Presets buttons allow for creation, modification and deletion of preset collections of targets.

## Cards
* Overview
  * This card is displayed once a session is started and provides high level information such as the Report GUID and the duration of the session.
* User Defined Targets
  * This card displays the top-level information for the targets defined by the user and is updated in real time.
* Traceroute Targets
  * This card displays the traceroute pings, similar to a [MTR Test](https://en.wikipedia.org/wiki/MTR_(software)) allowing for full visibility into the current status of the session for each hop along the way.

## Preset Manager
![Preset Manager](https://github.com/user-attachments/assets/b27e7dbe-26e3-4455-a0cc-833577338df7)

Click on the "+" button to create a new preset, the "pencil" button to edit the currently selected preset or the "X" button to delete the currently selected preset.

> [!TIP]
> Each Preset can hold many targets. Be sure to add all targets you want to monitor for a specific session to the same Preset.

> [!TIP]
> When typing in the "Target Address to Add" field, hitting the [ENTER] key is a quick way to add the address you typed. Targets can be deleted by right-clicking on them and selecting "Delete" or by left-clicking on them and hitting the [DELETE] key on the keyboard.

## Details Pane
![Details Pane](https://github.com/user-attachments/assets/c03407e2-6be1-43ff-9230-b02559379468)
> [!IMPORTANT]
> The information displayed in the Details Pane updates via the same events that update the data cards. If the session is no longer active, the Details Pane won't update when you change your selection in the data cards.

> [!NOTE]
> The chart displays up to three minutes worth of information at a time.

# History Viewer
## Loading Previous Sessions
![Sessions Pane](https://github.com/user-attachments/assets/a536c18a-56ce-4c4a-bfd4-4e2c862b0d05)
On first load, an empty datagrid is displayed with the available columns for data shown at the top. Click on the "Load" button to display all available sessions to load into the datagrid and the "Select" button to load in the selected session.

## Filters
![Filters Pane](https://github.com/user-attachments/assets/f031c89f-2e7b-4ba3-8578-c3792decc3a0)

The Filters pane lets you select specific filters and operators to narrow down the results shown in the datagrid. Add the defined filters to the list using the "Add Filter" button, then click on "Apply All Active Filters" when ready to filter the available data.

The available filters are as follows:
* Current Latency
* Lowest Latency
* Highest Latency
* Average Latency
* Lost Packet
* Timestamp
* User-Defined Target
* Traceroute Target
