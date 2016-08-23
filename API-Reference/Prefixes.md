

## Prefixes

Get Prefixes
-------------
```shell
GET /prefixes
```

Returns a list of all of the prefixes being watched.

### Sample response data
```json
{
  "items": [
    {
      "prefix": "PRE"
    },
    {
      "prefix": "DEV"
    },
    {
      "prefix": "PROD"
    }
  ]
}
```


Add Prefix
----------

```shell
POST /prefixes/{prefix}
```
Adds a new prefix to the replication watcher.


Remove Prefix
-------------

```shell
DELETE /prefixes/{prefix}
```

Removes a prefix from the replication watcher.
