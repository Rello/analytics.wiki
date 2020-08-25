Analytics features a REST API to update data from external applications.

**This only applies to reports of type "Internal Database"**

1. create an application password for the api connection in user->setting->security
2. use the endpoint .../nextcloud/apps/analytics/api/1.0/adddata/{datasetId}
3. use the POST method
4. provide the parameters

# V1.0
## add data
/nextcloud/apps/analytics/api/1.0/adddata/{datasetId}

required parameters: 
* "dimension1"
* "dimension2"
* "dimension3"


# V2.0
## add data
/nextcloud/apps/analytics/api/2.0/adddata/{datasetId}

required parameters: 
* parameters have to be named like set up in the dataset definition with there display names (e.g. 'Column 1', 'Average Value")

## remove data


***
Example CURL:

`curl -u user:password -d '{"dimension1": "x", "dimension2": "x", "dimension3": "333,3"}' -X POST -H "Content-Type: application/json" http://***/nextcloud/apps/analytics/api/1.0/adddata/10
`

Example python:

`user = 'user'
passw = 'password'
headers = {'Content-Type': 'application/json'}
url = 'http://xxx/nextcloud/apps/analytics/api/1.0/adddata/' + '20'
now = datetime.now().strftime('%Y-%m-%d %H:%M:%S')
payload = {'dimension1': sensor, 'dimension2': now, 'dimension3': value}
r = requests.post(url, json=payload, headers=headers, auth=(user, passw))
`

***

### Error Codes

* UNKNOWN = 9001
* MISSING_PARAM = 9002
* NOT_FOUND = 9003
* NOT_ALLOWED = 9004