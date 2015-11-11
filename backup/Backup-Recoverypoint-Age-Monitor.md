# Recovery point age monitor

## Summary

The monitor check for the age of the most recent recovery point for the item. If it is older than the specified threshold an alert is raised. Basically it means you don't have an up to date backup of the resource.

## What can I do?

There are three known causes of errors:

1. OMS endpoints are having troubles (this can happen, but it is unlikey for an extended time)
2. Your having problems with connectivity from the Pool members to the cloud
3. The runas account used for connecting is no longer valid (for example has benn disbaled or has an expired password)

The alert context should report a detailed error message if any, start troubleshooting form there and check the known errors first

## Configuration

|Option|Definition|Default
|------|------|------|
|Interval seconds|Amount of time in seconds between checks for connectivity!3611 seconds|
|Sync Time|Optional time within the hour to sync the check execution to||
|Timeout Seconds|Amount of time in seconds to wait for script execution and hance for API Search response|30 seconds|
|TraceLevel|Debugging level (0-5) *anything above 2 will log clear text password in eventlog*|2|
|FailureCondition|RegEx to be cheked against the job result status for failures|Failed|
|MaxAgeHours|The threshold in hours after which a recovery point is considered obsolete. If set at 0 the threshold is based on the protection policy. If it is a daily policy it alerts after 28 hours, if it is a weekly policy it alerts after 7 days and 12 hours|0|
|LookbackDays|Number of days to search runs for. It basically instruct the code to look back this number of days to look for job runs|15|





