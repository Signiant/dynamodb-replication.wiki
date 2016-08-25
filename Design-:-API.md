The API component provides the back end functions called by the API.  These functions provide a way to easily and safely manage the replication solution. 

See the [API Reference](https://github.com/Signiant/dynamodb-replication/wiki/API-Reference) for information on using the APIs.
The component structure is broken down into directories to match the api resources.

## Functions

### tables/get.js &nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;&nbsp;&nbsp;&nbsp; [\[src\]](https://github.com/Signiant/dynamodb-replication/blob/master/lambda/api/tables/get.js)
Gets DynamoDB table data.  This function does a full table scan and returns the result.  

### tables/replications/post.js &nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;&nbsp;&nbsp;&nbsp; [\[src\]](https://github.com/Signiant/dynamodb-replication/blob/master/lambda/api/tables/replications/post.js)
Adds a new replication.  This function adds a new item to the controller table int the *VALIDATE_SOURCE* step.  

### tables/prefixes/delete.js &nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;&nbsp;&nbsp;&nbsp; [\[src\]](https://github.com/Signiant/dynamodb-replication/blob/master/lambda/api/tables/replications/delete.js)
Deletes a replication.  This function updates the replication item in the controller table, setting its step to **STOP_REPLICATION**, thereby triggering the deletion process.  

### tables/prefixes/post.js &nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;&nbsp;&nbsp;&nbsp; [\[src\]](https://github.com/Signiant/dynamodb-replication/blob/master/lambda/api/tables/prefixes/post.js)
Adds a new prefix to be replicated.  This function adds a new entry to the prefix table.

### tables/prefixes/delete.js &nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;&nbsp;&nbsp;&nbsp; [\[src\]](https://github.com/Signiant/dynamodb-replication/blob/master/lambda/api/tables/prefixes/delete.js)
Removes a repicated prefix.  This function removes the entry for the prefix from the prefix table.  

### tables/metrics/get.js &nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;&nbsp;&nbsp;&nbsp; [\[src\]](https://github.com/Signiant/dynamodb-replication/blob/master/lambda/api/metrics/get.js)
Gets metric data.  This function retrieves metrics from CloudWatch based on the URL parameters of the request.