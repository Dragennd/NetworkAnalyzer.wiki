![Settings](https://github.com/user-attachments/assets/7a24a2fb-146f-44f0-ba5f-911254bd3b65)

## Available Settings
You can modify the following settings, each broken out into app-wide categories.
### General
* Build Version - provides the current version
* Build Date - provides the date of the current release
* Last Checked for Updates - provides the date of the last time the user checked for an update
* Check for Updates - a button to perform the action of checking for a new version
* Launch Help Wiki - opens the user's default browser to this Wiki
* Default Theme - allows the user to choose between Light and Dark themes

### Database
* Database Size - displays the current size of the SQLite Database file
* Reset All Databases - button which empties all of the tables in the database
* Reset All Latency Monitor Data - button which empties the tables utilized by the Latency Monitor feature
* Reset All IP Scanner Data - button which empties the tables utilized by the IP Scanner feature

### Latency Monitor
* Max Hops - defines the max amount of hops a traceroute will go before stopping
* Clear Presets - button which deletes all of the presets defined by the user in the Latency Monitor

### IP Scanner
* Default Scan Mode - defines the scan mode used out of the box by the IP Scanner: Auto or Manual
* Default Port Scan Type - defines the amount of ports to be scanned by default, available in three versions: Common, Full, Custom

### Reports
* Max Jitter - defines the upper end of the allowable jitter range before declaring a packet to have an abnormal latency for purposes of Latency Monitor report generation
  * Jitter is defined as "the variation in time delay (latency) between data packets arriving at their destination"
* Default Report Generation Mode - defines the type of report to be generated initially: CSV or HTML