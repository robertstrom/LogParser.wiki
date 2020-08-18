# LogParser Tips and Tricks

## Adding a Log File that Log Parser does not know about

The information in this post solved my problem in accessing the **ForwardedEvents** log
https://social.technet.microsoft.com/Forums/en-US/fdcba082-a281-4038-9931-0aebdec6e816/how-to-access-quotapplications-and-services-logsquot-with-logparser?forum=ITCG

`Ok, I have found it. Logparser checks "HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\services\eventlog" for event logs. When I created a key named "Microsoft-Windows-PrintService/Operational", I have succesfully reached this log.

I have created this key: 

HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\Eventlog\Microsoft-Windows-PrintService/Operational`


Using the information from the post linked above I was able to add the **ForwardedEvents.evtx** log file to the registry to make the file available to Log Parser. I created a new registry key named **ForwardedEvents** and then created a **RegDWORD** named **File** and added the full path to the **ForwardedEvents.evtx** file. I'm not sure if it's absolutely necessary to add the RegDWORD with the file patch information but it made sense to me and it's working.

** PowerShell Commands to create the registry key and the value **

`New-Item -Path HKLM:\SYSTEM\CurrentControlSet\Services\EventLog -Name ForwardedEvents`

`New-ItemProperty -Path HKLM:\SYSTEM\CurrentControlSet\Services\EventLog\ForwardedEvents -Name File -Value "C:\Windows\System32\winevt\Logs\ForwardedEvents.evtx"`

![Adding ForwardedEvents.evtx file to registry so that LogParser will see it](https://github.com/robertstrom/LogParser/blob/master/LogParser_AddingForwardedEventsLog.JPG)

Some LogParser Commands to query the **ForwardedEvents** Log

[Exporting the entire log to CSV](https://github.com/robertstrom/LogParser/blob/master/extract-complete-eventlog.txt)

[Exporting specific eventID's to CSV](https://github.com/robertstrom/LogParser/blob/master/export-specfic-eventIDs.txt)

[Export multiple EventIDs to XML](https://github.com/robertstrom/LogParser/blob/master/export-multiple-EventIDs-toXML.txt)