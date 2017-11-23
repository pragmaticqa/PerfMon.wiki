# Welcome to the perfmon wiki!

Azure Diagnostics can be enabled on any azure service - VMs, Service Fabric clusters that hosts custom application code etc. Diagnostics can be configured to capture performance counters from all nodes that host the application. 

The purpose of this utility is to download the performance counters from Azure Diagnostics storage account and merge it with results of loadtest run using Visual Studio on-prem / VSTS (Cloud based load tests). Thus providing a way to have an offline record of system's performance during test execution. If this tool is not used, alternative is to refer to Application Insights / OMS for past records on system performance which is not always straight forward. 
This utility will save time and helps anyone analyzing load test results by merging system performance records into visual studio load test results. 

Can be run in two ways
1. Specify a runid of load test run present in loadtest database of visual studio - the utility will download performance counters for the test's duration and will load the counter values into the database. No need to refer to app insights / OMS anymore for this data as results will now contain the required details. 

2. Specify a custom duration when you don't have a test, in this mode the arguments would contain a start time and end time ex. Perfmon.exe -st:"11/17/2017 10:00:00" -ed:"11/17/2017 10:10:00" - a duration of 10 minutes on Nov 17th - starting from 10 AM to 10:10 AM - in this mode, results will / cannot be merged into loadtest result as we do not have an existing test, so counters will be downloaded and stored as a .csv file locally in a folder specified in app.config file. 

App.Config has settings for 
1. LoadTest database 
2. Diagnostics storage account 
3. Table name that the tool will need to create for using as a staging table to load performance counters into database
4. Location of CSV file incase of using the tool without a test id. 