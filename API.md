The REST API only applies to reports of type "Internal Database".
1. create an application password for the api connection in user->setting->security
2. use the POST method

***

* V1.0
    * [addData](https://github.com/Rello/analytics/wiki/API#add-data)
* V2.0
    * [addData](https://github.com/Rello/analytics/wiki/API#adddata)
    * [removeData](https://github.com/Rello/analytics/wiki/API#removeData)
* V3.0
    * [data add](https://github.com/Rello/analytics/wiki/API#data-add)
    * [data delete](https://github.com/Rello/analytics/wiki/API#data-delete)
    * [data get](https://github.com/Rello/analytics/wiki/API#data-get)
    * [dataset index](https://github.com/Rello/analytics/wiki/API#dataset-index)
    * [report index](https://github.com/Rello/analytics/wiki/API#report-index)
    * [report Detail](https://github.com/Rello/analytics/wiki/API#report-detail)
* V4.0
    * [data add](https://github.com/Rello/analytics/wiki/API#data-add)
***

# V1.0
## add data
Add one data record to a dataset

Endpoint
* `/nextcloud/apps/analytics/api/1.0/adddata/{datasetId}`

Format
* `{"dimension1": "x", "dimension2": "x", "dimension3": "333,3"}`

# V2.0
## addData
Endpoint
* `/nextcloud/apps/analytics/api/2.0/adddata/{datasetId}`

Format
<pre><code>see V3</code></pre>

## removeData
Endpoint
* `/nextcloud/apps/analytics/api/2.0/deletedata/{datasetId}`

Format
<pre><code>see V3</code></pre>

# V3.0
## data add
Add one or many data records. All records need to be provided in a data array []

Endpoint
* `POST /nextcloud/apps/analytics/api/3.0/data/{datasetId}/add`

Format
<pre><code>{
    "data":[
        {
            "dimension1": "x", 
            "dimension2": "y",
            "value": "1,1"
        },
        {
            "Column 1": "x", 
            "Free Text": "y",
            "Percentage": "12"
        }
    ]
}</code></pre>
* parameters can be named by the technical identifiers ('dimension1', 'dimension2', 'value')
* parameters can be named like in the dataset definition (e.g. 'Column 1')

## data delete
Remove existing data from a dataset. Wildcards are allowed. Both parameters are mandatory.

Endpoint
* `POST /nextcloud/apps/analytics/api/3.0/data/{datasetId}/delete`

Format
<pre><code>{
    "delete":[
        {
            "dimension1": "x", 
            "dimension2": "y"
        },
        {
            "Column 1": "a*", 
            "Free Text": "*"
        }
    ]
}</code></pre>

## data get
Get all data for a report

Endpoint
* `GET /nextcloud/apps/analytics/api/3.0/data/{reportId}`

## dataset index
List of all datasets

Endpoint
* `GET /nextcloud/apps/analytics/api/3.0/datasets`

## report index
List of all reports

Endpoint
* `GET /nextcloud/apps/analytics/api/3.0/reports`

## report detail
Metadata of a report

Endpoint
* `GET /nextcloud/apps/analytics/api/3.0/report/{reportId}`

# V4.0
## data add
Add one or many data records. All records need to be provided in a data array []
**As of v4, %currentDate% will be parsed with the format Y-m-d. v3 is used for localized format**

Endpoint
* `POST /nextcloud/apps/analytics/api/4.0/data/{datasetId}/add`

Format
<pre><code>see V3</code></pre>


***
Example CURL:

`curl -u user:password -d '{"data":[{"dimension1": "x", "dimension2": "x", "dimension3": "333,3"}]}' -X POST -H "Content-Type: application/json" http://***/nextcloud/apps/analytics/api/2.0/adddata/10
`

`curl -u user:password -X GET -H "Content-Type: application/json" https://***/nextcloud/apps/analytics/api/3.0/data/52`

Example python:

`user = 'user'
passw = 'password'
headers = {'Content-Type': 'application/json'}
url = 'http://xxx/nextcloud/apps/analytics/api/1.0/adddata/' + '20'
now = datetime.now().strftime('%Y-%m-%d %H:%M:%S')
payload = {"data":[{'dimension1': sensor, 'dimension2': now, 'value': value}]}
r = requests.post(url, json=payload, headers=headers, auth=(user, passw))
`

***

### Error Codes

* UNKNOWN = 9001
* MISSING_PARAM = 9002
* NOT_FOUND = 9003
* NOT_ALLOWED = 9004