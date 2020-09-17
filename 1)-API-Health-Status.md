# a) Getting API Health Check status 
## Purpose
Use below query to return health status of the API (UP|DOWN) along with proceed flag. 

> **Important:** _Please display the data entry form ONLY IF proceed flag is set to true._

***

```graphql

query GetApihealthCheckInfo {
  listApihealthCheckInfos(filter: {isActive: {eq: true}}) {
    items {
      id
      isActive
      lastUpdated
      message
      proceed
      status
      createdAt
    }
  }
}
```

## Sample result if API is up
If API is operational (UP), below response is returned

```json
{
  "data": {
    "listApihealthCheckInfos": {
      "items": [
        {
          "id": "a28d1339-a4d0-46a6-ba27-750a9ec391b0",
          "isActive": true,
          "lastUpdated": "2020-09-17T00:00Z",
          "message": "API is operational.",
          "proceed": true,
          "status": "UP",
          "createdAt": "2020-09-17T22:13:44.934Z"
        }
      ]
    }
  }
}
```
## Sample result if API is down
If the API is down, below response is returned

```json
{
  "data": {
    "listApihealthCheckInfos": {
      "items": [
        {
          "id": "366ec54d-8771-49c9-bf68-d900a102da48",
          "isActive": true,
          "lastUpdated": "2020-09-17T00:00Z",
          "message": "API is down for maintenance.",
          "proceed": false,
          "status": "DOWN",
          "createdAt": "2020-09-17T21:59:30.203Z"
        }
      ]
    }
  }
}


```
# b) Reference Mutations for Admins
## Purpose
In this scenario, API is set to down status first, and then becomes online later. 
Behind the scenes, these are the queries run by Admin UI

```graphql

# API is down for maintenance
mutation APisDown {
  createApihealthCheckInfo(input: 
    {
      id: "1",
      isActive: true, 
      lastUpdated: "2020-09-17T00:00Z", 
      proceed: false, 
      status: DOWN, 
      message: "API is down for maintenance."
    }) {
    id
    isActive
    lastUpdated
    message
    proceed
    status
    updatedAt
  }
}
```

Response
```json
{
  "data": {
    "createApihealthCheckInfo": {
      "id": "1",
      "isActive": true,
      "lastUpdated": "2020-09-17T00:00Z",
      "message": "API is down for maintenance.",
      "proceed": false,
      "status": "DOWN",
      "updatedAt": "2020-09-17T22:45:57.618Z"
    }
  }
}
```
API is now UP. de-activate previously active status

```graphql

mutation APIisUP {
  # de-activate previously active status
  updateApihealthCheckInfo
  (input: 
    {id: "1", isActive: false}),
     condition: {isActive: {eq: true}}
 {
    id
    createdAt
    updatedAt
    message
    proceed
  }
}
 # create new status
  createApihealthCheckInfo(input: 
    {
      id: "2",
      isActive: true, 
      lastUpdated: "2020-09-17T00:00Z", 
      proceed: true, 
      status: UP, 
      message: "API is operational."
    }) {
    id
    isActive
    lastUpdated
    message
    proceed
    status
    updatedAt
  }
}
```

Response

```json
{
  "data": {
    "updateApihealthCheckInfo": {
      "id": "1",
      "createdAt": "2020-09-17T22:45:57.618Z",
      "updatedAt": "2020-09-17T22:47:00.023Z",
      "message": "API is down for maintenance.",
      "proceed": false
    },
    "createApihealthCheckInfo": {
      "id": "2",
      "isActive": true,
      "lastUpdated": "2020-09-17T00:00Z",
      "message": "API is operational.",
      "proceed": true,
      "status": "UP",
      "updatedAt": "2020-09-17T22:47:00.065Z"
    }
  }
}

```

Latest Query results
```graphql
query GetHealthGenStatus {
  listApihealthCheckInfos(filter: {isActive: {eq: true}}) {
    items {
      id
      isActive
      lastUpdated
      proceed
      message
      status
      updatedAt
    }
  }
}
```

Response

```json
{
  "data": {
    "listApihealthCheckInfos": {
      "items": [
        {
          "id": "2",
          "isActive": true,
          "lastUpdated": "2020-09-17T00:00Z",
          "proceed": true,
          "message": "API is operational.",
          "status": "UP",
          "updatedAt": "2020-09-17T22:47:00.065Z"
        }
      ]
    }
  }
}
```
