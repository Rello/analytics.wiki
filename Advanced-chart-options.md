Analytics is using a predefined set of chart options to work with most use cases and devices. If specific options are required, the chart can be manipulated on per-report level.

Advanced chart options can be entered in the report definition below the chart type

![Screenshot 2020-04-01 at 23 19 47](https://user-images.githubusercontent.com/13385119/78187847-7cab1480-746f-11ea-8cd1-99fdba7df51f.png)

The format needs to match the chartjs api. e.g.:
https://www.chartjs.org/docs/latest/axes/cartesian/time.html

### Examples from user questions:

* change the x-axis to write months and not days <br>`{"scales": {"xAxes": {"time": {"unit" : "month"}}}}`

* Input data just has day/month like "12.03" and missing year <br>`{"scales": {"xAxes": {"time": {"parser" : "DD.MM"}}}}`

* Input data is based on unix timestamp <br>`{"scales": {"xAxes": {"time": {"parser" : "X"}}}}`

* change the standard y-axis by using "primary" <br> `{"scales": {"primary":{"min": -10, "max": 40}}}`