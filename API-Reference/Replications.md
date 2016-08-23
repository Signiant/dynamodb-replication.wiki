## Replications

Get replications
--------------------
```shell
GET /replications
```

Returns information about all replications stored in the controller table.

### Sample response data
```json
{
  "items": [
    {
      "tableName": "SampleTableOne",
      "step": "REPLICATING",
      "state": "ACTIVE"
    },
    {
      "tableName": "SampleTableTwo",
      "step": "VALIDATING_REPLICA",
      "state": "IN_PROGRESS"
    }
  ]
}
```


Add Replication
--------------------
```shell
POST /replications/{table-name}
```

Adds a new replication for a DynamoDB table.


Remove Replication
--------------------

```shell
DELETE /replication/{table-name}
```

Stops replication of a DynamoDB table.
