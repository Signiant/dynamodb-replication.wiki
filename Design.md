The replication solution can be broken down into a number of logical components, each consisting of various related lambda functions.  These compenents are located under the lambda directory in the source.
Each component is located within its own directory, with each .js file representing an individual lambda function.  Typically, the main function for a component is named index.js.
# Replicator [-](https://github.com/Signiant/dynamodb-replication/tree/master/lambda/replicator)

### index.js [-](https://github.com/Signiant/dynamodb-replication/blob/master/lambda/replicator/index.js)

### metrics.js [-](https://github.com/Signiant/dynamodb-replication/blob/master/lambda/replicator/metrics.js)

# Controller [-](https://github.com/Signiant/dynamodb-replication/tree/master/lambda/controller)
The controller component is responsible for managing replications.  
# Watcher [-](https://github.com/Signiant/dynamodb-replication/tree/master/lambda/watcher)

## Alarm [-]()

## Prefix [-]()

# API [-](https://github.com/Signiant/dynamodb-replication/tree/master/lambda/api)