The watcher alarm component helps with monitoring the status of each replication.  It is responsible for creating and deleting CloudWatch alarms as replications are added and deleted.  

It consists of two lambda functions, each with their own CloudWatch event rule.

## Diagram
![Watcher Alarm Diagram](https://raw.githubusercontent.com/wiki/Signiant/dynamodb-replication/img/WatcherAlarm.png)  

## Alarms
A new CloudWatch alarm is created for each replicated table.  This alarm monitors the MinutesBehindRecord custom metric posted for the replication.  The state changes to alarm if the the maximum value remains over a configurable threshold for 5 periods of 60 seconds.  

*Note:* CloudWatch alarms trigger if each period is breaching, as well is if at least one period is breaching and the rest are missing.  This means that it may generate a false positive when enabling replication on tables that have not been written to in however long the period is. 

## Functions  

### Create &nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;&nbsp;&nbsp;&nbsp; [\[src\]](https://github.com/Signiant/dynamodb-replication/blob/master/lambda/watcher/alarm/create.js)  
The create function is triggered by a CloudWatch event rule whenever a new event source mapping is added to the replicator function.  It posts a fake data point to the metric before creating the alarm, as CloudWatch can only create alarms on metrics that already exist.
### Delete &nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;&nbsp;&nbsp;&nbsp; [\[src\]](https://github.com/Signiant/dynamodb-replication/blob/master/lambda/watcher/alarm/delete.js) 
The delete function is triggered by a CloudWatch event rule whenever an event source is deleted from the replicator function.  It deletes the CloudWatch alarm for the event source, if one exists.