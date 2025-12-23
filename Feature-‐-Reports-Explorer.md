![Reports Explorer](https://github.com/Dragennd/NetworkAnalyzer/blob/main/Images/report_explorer.png)

> [!TIP]
> Upon successfully generating a report, a small popup message will be displayed informing you of the creation of the report and the Windows File Explorer will be launched to simplify access to the new report.

> [!NOTE]
> Reports are named based on the date and time they were generated. If a new Latency Monitor report is created on July 12, 2025 at 07:29:30 in the morning, the report will be named LM-07-12-2025-07-29-30 based off of the precise time when the report was generated.  
>  
> This is a feature which cannot be changed at this time.

## Functionality
* Displays all sessions which have been completed under the Available Session Data Card.
  * These entries contain the information related to the session to allow for generating a report from all of the data stored in the SQLite Database
* Report generation can occur once a report has been selected.
  * If a Latency Monitor report has been selected, additional functionality is available which allows for defining a time range for the data to use for generating the report.