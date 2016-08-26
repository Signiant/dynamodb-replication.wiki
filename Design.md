The replication solution is broken down into a number of components. Each component has it's own purpose, and is composed of one or more Lambda functions.  These compenents are located under the lambda directory in the source.
Each component is located within its own directory, with each .js file representing an individual lambda function.

## Diagram

![Component Design Diagram](https://raw.githubusercontent.com/wiki/Signiant/dynamodb-replication/img/Design.png)  
*High level component interaction*

## Components
* [Replicator](https://github.com/Signiant/dynamodb-replication/wiki/Design-:-Replicator)
* [Controller](https://github.com/Signiant/dynamodb-replication/wiki/Design-:-Controller)
* [Watcher](https://github.com/Signiant/dynamodb-replication/wiki/Design-:-Watcher)
* [API](https://github.com/Signiant/dynamodb-replication/wiki/Design-:-API)  

## Interaction