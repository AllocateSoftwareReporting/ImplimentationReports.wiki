### Support - File Import   
`Version``        `Task Runner 8.10+`
> The Support File Import report will return the pending service task logs for the File Import Task and provide the next Run Time.

### Support -  Log Collection 
This report has been found useful on Version 8.10 when file Import Tasks were Queued up.
  FileImport.rdl 
Task Runner  8.10+    
The Support Log Collection report will return the pending service task logs for the Biometric Log Collection Task and provide the next Run Time.

### Support -  Notification
This report has been found useful on Version 8.10 when the service created a backlog of Log Collection Tasks.
  LogCollection.rdl 
Task Runner  8.10+     
The Support Notification report will return the pending service task logs for the Notification Task and provide the next Run Time.

### Support -  Record Sync
This report has been found useful on Version 8.10 when the Email Errors Task was pushing the Notification Task out and preventing it from running.
  Notification.rdl 
Task Runner  8.10+     
The Support Record Sync report will return the pending service task logs for the Record Sync Task and provide the next Run Time.

### Support - Service Task Log
This report has been found useful on Version 8.10 when the service created a backlog of  Record Sync Tasks.
  RecordSync.rdl 
 Task Runner 8.10+      
The Support  Service Task Log Report will return the Details of a single Service Task Log by ID.

### Support - Terminal Errors
This report has been found useful on Version 8.10 to work out why a task has been failing.
  ServiceTaskLog.rdl 
Task Runner  8.10      
The Support Terminal Error Task Report will return all Errors from the last 24 hours.

### Minutia Report   
Task Runner 8.10+
This report has been found useful on Version 8.10 when Terminals have connection Problems for long periods. 
This Support Minutia report will return the status of all of the minutiae registrations for a specified employee on all the devices. This report is to be used when trying to understand whether an employees fingerprint has been registered against all devices.

00 => Fingerprint Sent with no errors

INS => The fingerprint is awaiting insert to the device

DEL => The fingerprint will be removed and inserted to the device

FC => The specified User ID is already used in the database.
  Advanced Support - Minatue Registrations.rdl 

### Task Log List  
Task Runner 8.10+ Support - Task Log List  This Support Task Log List will return a list of all the tasks in the selected status, with the ability to jump forward to a specified number of characters. This has been found useful in either identifying a specific error in a detail, returning a list of specified tasks for trouble shooting, or identification whether tasks of a certain type are running etc. NoCharServiceTaskLog.rdl 

### File Import Error Details 
Task Runner 8.10+ Support - File Import Error Details  
This Support File Import Error Details report will return all the errors encountered during a file or payroll import for a given task ID. This has been found useful when trouble shooting why a specific file import or payroll import is causing an error. It groups the XML and formats the error in a readable format.

###  Support - Rebuild Terminal 
 ServiceTaskLogDetail.rdl 
Swipe Module  8.10+     The Support - Rebuild Terminal report will run the logic which should happen when the Rebuild Button is clicked within the client - their is a current bug within 8.12, please use this report instead.  

