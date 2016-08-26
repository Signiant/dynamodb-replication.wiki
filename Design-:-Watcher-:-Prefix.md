The watcher prefix component is responsible for automatically adding and removing replications for prefixed dynamodb tables.  It consists of a DynamoDB table, two CloudWatch event rules, and three Lambda functions.

## Diagram
### Create and Remove Functions
![Watcher Prefix Create/Remove Diagram](https://raw.githubusercontent.com/wiki/Signiant/dynamodb-replication/img/WatcherPrefixCD.png)

### Init Function
![Watcher Prefix Init Diagram](https://raw.githubusercontent.com/wiki/Signiant/dynamodb-replication/img/WatcherPrefixInit.png)

## Functions 
### Create &nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;&nbsp;&nbsp;&nbsp; [\[src\]](https://github.com/Signiant/dynamodb-replication/blob/master/lambda/watcher/prefix/create.js) 

### Delete &nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;&nbsp;&nbsp;&nbsp; [\[src\]](https://github.com/Signiant/dynamodb-replication/blob/master/lambda/watcher/prefix/delete.js) 

### Init &nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;&nbsp;&nbsp;&nbsp; [\[src\]](https://github.com/Signiant/dynamodb-replication/blob/master/lambda/watcher/prefix/init.js) 
The init function is run whenever a new prefix is added to the prefix table. It will find all existing tables matching the new prefix.  For each prefixed table, the init function constructs and posts a custom CloudWatch event to be picked up by the Create function.