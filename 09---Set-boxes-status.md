***
# Purpose
Allows a user to set the delivery status for a donation box. 

# Data displayed on the screen
A list of donation boxes and their status code.

# Query: Get BoxStatus Enum values
Run the following introspection query to get list of possible Box Status values

```graphql

query GetBoxStatusEnumValues {
  GetBoxStatusEnumValues: __type(name: "BoxStatus") {
    name, enumValues (includeDeprecated : false) {
      name
    }
  }
}

```

Response
```json
{
  "data": {
    "GetBoxStatusEnumValues": {
      "name": "BoxStatus",
      "enumValues": [
        {
          "name": "NEW"
        },
        {
          "name": "PACKAGED"
        },
        {
          "name": "PICKUP_IN_TRANSIT"
        },
        {
          "name": "PICKUP_COMPLETED"
        },
        {
          "name": "READY_TO_SHIP"
        },
        {
          "name": "IN_TRANSIT"
        },
        {
          "name": "DELIVERED"
        },
        {
          "name": "FAILED_TO_DELIVER"
        },
        {
          "name": "CANCELLED"
        },
        {
          "name": "REJECTED"
        },
        {
          "name": "DAMAGED"
        },
        {
          "name": "PARTIALLY_DAMAGED"
        },
        {
          "name": "LOST"
        },
        {
          "name": "DUPLICATE"
        },
        {
          "name": "DIVERTED"
        },
        {
          "name": "ERROR"
        }
      ]
    }
  }
}
```


# Query: Get List of Boxes by destination location
Query all boxes along with their tracking information by location Info Id. To obtain Location Info Id, see [here](https://github.com/helpaidafrica/helpaidafrica-api/wiki/07-Enter---Select-Destination)

```graphql
query GetBoxesForLocation {
  BoxLocationInfoByLocationInfoId(locationInfoID: "2", filter: {isActive: {eq: true}}) {
    items {
      boxID
      isActive
      trackingInfo {
        timeOfDelivery
        userID
        notes
        id
      }
      box {
        isActive
        status
      }
    }
  }
}
```

Response
```json
{
  "data": {
    "BoxLocationInfoByLocationInfoId": {
      "items": [
        {
          "boxID": "2020-08-A-Box-1",
          "isActive": true,
          "trackingInfo": {
            "timeOfDelivery": "2020-09-21T00:00:00Z",
            "userID": "1",
            "notes": "some notes",
            "id": "1"
          },
          "box": {
            "isActive": true,
            "status": "DELIVERED"
          }
        },
        {
          "boxID": "2020-08-A-Box-2",
          "isActive": true,
          "trackingInfo": {
            "timeOfDelivery": "2020-09-21T00:00:00Z",
            "userID": "1",
            "notes": "some notes",
            "id": "1"
          },
          "box": {
            "isActive": true,
            "status": "DELIVERED"
          }
        }
      ]
    }
  }
}
```

---

# Mutation: Set box status
Maintain status of these boxes on the client side. Please save changes to the backend database ONLY upon user clicking the submit button in [add or edit tracking info](https://github.com/helpaidafrica/helpaidafrica-api/wiki/06-Add-or-Edit-Tracking-Info) step. 


---
# Screenshot
![added boxes](https://github.com/helpaidafrica/HelpAidAfrica_App/blob/master/screenshots/Figma/pg11-added-boxes.jpg?raw=true) 
