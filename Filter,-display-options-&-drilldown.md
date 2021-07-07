For reports based on stored data (type "internal database"), the data can be filtered and the drilldown changed.

![Bildschirmfoto 2021-01-02 um 10 08 02](https://user-images.githubusercontent.com/13385119/103454250-6a058a80-4ce2-11eb-835b-67f9b5a372a8.png)

* Filters in reports are **not** saved automatically
* Use the save icon (warning color on the right)
* A report is reset to its saved state when reopening


## Filter
* any column besides the key figure can be selected
* available operators are =, >, <, IN (list of values), LIKE (contains)
* only one filter per column
* existing filters will be overwritten by new one

> ![Filter](https://user-images.githubusercontent.com/13385119/86971738-f7bc4f00-c171-11ea-8a02-f1b740d4970d.png)

## Drilldown
* the display of a column can be deactivated
* the key figures are aggregated/summed, when a column is removed

> ![Drilldown](https://user-images.githubusercontent.com/13385119/86971763-030f7a80-c172-11ea-9bc3-31946102be27.png)

## Display options
* select if a data series should be connected to the primary or secondary axis
* change the chart type of individual data series

> ![Options](https://user-images.githubusercontent.com/13385119/86971751-fe4ac680-c171-11ea-948e-5dba93bb7f77.png)

## Filter permissions for shared reports
> ![Bildschirmfoto 2020-12-19 um 20 20 22](https://user-images.githubusercontent.com/13385119/102697638-a1caf780-4237-11eb-8bbb-e3d55913755c.png)

Permission given:
- When opening the report, the saved filter status from the report owner will be set
- the user can change the filter and navigate within the report
- the settings are not saved. the report is back to initial when re-opened

Permission not given:
- the user will only see the navigational state which was set by the report owner