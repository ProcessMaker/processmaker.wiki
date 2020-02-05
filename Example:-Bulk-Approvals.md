1. Install package-data-sources
1. Generate token for admin user
1. Create new data source. Set auth to bearer token and set the token
1. Add new list endpoint GET: http://pm.local.processmaker.com/api/1.0/tasks?&include=data&pmql=(request%20%3D%20%22Application%22)%20AND%20(task%20%3D%20%22Approval%22)%20AND%20(status%20%3D%20%22In%20Progress%22)
1. Import processes. Leave all assignments to defaults
1. Edit 'Bulk Approval' process.
1. Add a data source connector between 'start event' and 'bulk approve form'
1. Set the data source
1. For Form Data, set a key 'tasks' with a value 'data