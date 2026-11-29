![Reports Explorer](https://github.com/user-attachments/assets/8df3fae7-a900-4d12-a995-dcd0398a64d1)

Click on the "New" button to begin the process of generating a new report and click on the "Refresh" button to refetch from the database to get any new session data which may have been generated since the list was initially loaded.

> [!NOTE]
> Reports are named based on the date and time they were generated. If a new Latency Monitor report is created on July 12, 2025 at 07:29:30 in the morning, the report will be named LM-07-12-2025-07-29-30 based off of the precise time when the report was generated.  

## Functionality
* Displays all sessions which have been completed in the Available Session datagrid.
  * These entries contain the information related to the session to allow for generating a report from all of the data stored in the SQLite Database.
* Report generation can occur once a report has been selected.
  * If a Latency Monitor report has been selected, additional functionality is available which allows for defining a time range for the data to use for generating the report.