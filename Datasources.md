## Available Data sources
Data sources are the source of data for reports. The data can be accessed in realtime or via data loads, depending on the report type setting

The following data sources are currently available
* `External file: csv` read csv data from an external source via a url
* `Local File: csv` read csv data form a nextcloud file
* `Local File: Spreadsheet` read data form a spreadsheet (e.g. excel) within nextcloud files
* `GitHub` read the download statistics of a repository (e.g. your nextcloud app)
* `HTML grabber` regex extractor für websites

## Automation
`Dataset maintenance => Dataset => Automation`
### Data load
Every data source can be used for automated data loading. After configuration, a job can be schedules every hour of every day

1. Select a data source type and press "+"
2. Enter the specific settings for the data source
3. `Timestamp of data load` this option can be used to add the timestamp of the data load to every data record. This is usefull to create historic reports
4. `Delete data before load` this option is used when a full refresh of all data is requested. All data will be removed before the load
5. `Test run` when the flag is set, the data load can be simulated and the expected result will be shown for debugging purposes
6. The job can be scheduled with the Nextcloud job scheduler

![Bildschirmfoto 2022-12-05 um 14 04 34](https://user-images.githubusercontent.com/13385119/205644176-59c349d7-7bcb-457b-a74e-b419ba36e368.png)


### Data deletion
Data deletion can be used to perform a regular data set cleanup to delete data e.g. of last month automatically