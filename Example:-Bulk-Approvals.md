1. Install package-data-sources
1. Generate a token for admin user
1. Create a new data source. Set auth to 'bearer token' and set the token from above.
1. Add a new list endpoint GET: `http://pm.local.processmaker.com/api/1.0/tasks?&include=data&pmql=(request%20%3D%20%22Application%22)%20AND%20(task%20%3D%20%22Approval%22)%20AND%20(status%20%3D%20%22In%20Progress%22)`
   - Replace `http://pm.local.processmaker.com` above with your PM4 server.
1. Import these 2 processes. Leave all assignments to defaults:
   - [Application.json](/files/Application.json)
   - [BulkApproval.json](/files/BulkApproval.json)
1. Edit 'Bulk Approval' process.
1. Add a 'data connector' node between 'start event' and 'bulk approve form'
1. In the Configuration, set the Data Connector to the one you created above
1. In Data Mapping, set a Form Data key 'tasks' with a value 'data'