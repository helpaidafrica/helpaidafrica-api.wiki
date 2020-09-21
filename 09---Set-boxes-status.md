***
# Purpose
Allows a user to set the delivery status for a donation box. 

# Data displayed on the screen
A list of donation boxes and their status code.


# Query: Get List of Boxes by destination location
Once we know the location Info Id, we can just query all boxes for it along with their tracking information.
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
# Query: Get Location Info Id by destination label
If you don't have the location info id, here is how to query for it
```graphql
# Get Location Info where location starts with Saba
query GetLocationInfoByDestination {
  listLocationInfos(filter: {locationLabel: {beginsWith: "Saba"}, isActive: {eq: true}}) {
    items {
      id
      isActive
      locationLabel
      longitude
      latitude
    }
  }
}

---

Response

```json
{
  "data": {
    "listLocationInfos": {
      "items": [
        {
          "id": "2",
          "isActive": true,
          "locationLabel": "Saba Islamic Center",
          "longitude": "-121.9605887",
          "latitude": "37.4213761"
        }
      ]
    }
  }
}

```
---

# Mutation: Set box status
Maintain status of these boxes on the client side. Please make any changes to the backend database ONLY when the user press [submit button](https://github.com/helpaidafrica/helpaidafrica-api/wiki/06-Add-or-Edit-Tracking-Info). 


---
# Screenshot
![added boxes](https://github.com/helpaidafrica/HelpAidAfrica_App/blob/master/screenshots/Figma/pg11-added-boxes.jpg?raw=true) 
