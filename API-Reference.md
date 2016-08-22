# Replications
## List Replications

* **URL**

  /replications

* **Method**

  `GET`

* **Request Parameters**

  None

* **Response**
  * **Code:** 200
  * **Content:** `{ items: [ { tableName: "SampleTable", "step": "VALIDATING_REPLICA", "state": "IN_PROGRESS" } ] }`
    

## Add Replication

* **URL**  

  /replications/:tablename

* **Method**

  `POST`

* **Request Parameters**

  None

* **Response Elements**

  None

## Delete Replication

* **URL**  

  /replications/:tablename

* **Method**

  `DELETE`

* **Request Parameters**

  None

* **Response Elements**

  None

# Prefixes

## List Prefixes

* **URL**

  /prefixes

* **Method**

  `GET`

* **Request Parameters**

  None

* **Response**
  * **Code:** 200
  * **Content:** `{ items: [ { prefix: "PRE" } ] }`