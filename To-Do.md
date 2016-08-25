Future changes/features (out of the scope for v1) 
* Better APIs (Proper responses, status codes, etc)
* Expanded APIs - current APIs are MVP for the [replication console](https://github.com/Signiant/dynamodb-replication-console.git) to function
* Built in (serverless?) table data copy
  * Scan table data to mock table stream?!?
* Table consistency monitoring  
  * [count compare](https://github.com/Signiant/dynamodb-count-compare) is the *good enough* solution for now
* Replicate configuration changes (capacity, indexes, etc.)
* Change directions (swap replica and master regions)