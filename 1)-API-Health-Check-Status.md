# a) getApiHealthCheck
## Purpose
Query returns health status of the API (UP|DOWN) along with proceed flag. 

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

## Result if API is up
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
## Result if API is down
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
# b) Mutations 
## Purpose
Below scenario, API is down first, and then becomes online. 

```graphQL
# API is down for maintenance
mutation createApihealthCheckInfoWithDownStatus {
  createApihealthCheckInfo(input: 
    {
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

# API is now UP. de-activate previously active status
mutation DeActivateApihealthCheckInfo {
  updateApihealthCheckInfo
  (input: 
    {
      id: "366ec54d-8771-49c9-bf68-d900a102da48", 
      isActive: false}) {
    id
    createdAt
    updatedAt
    message
    proceed
  }
}

# API is now UP. Create a new status 
mutation createApihealthCheckInfoWithUPStatus {
  createApihealthCheckInfo(input: 
    {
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
