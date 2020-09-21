***
# Purpose
Displays recent boxes entered by the user

# Data displayed on the screen
A list of donation box ids, content, delivery status, location.
 
---
# Query: Get List of Boxes by user
Below query returns boxes scanned by UserId=1, with latest values showing on top. 
Please make sure to filter out in-active data based on isActive flag

```graphql
# showing latest scanned item first
query BoxByUserId {
  BoxLocationByScannedUserId(scannedByUserID: "1", filter: {isActive: {eq: true}}, sortDirection: DESC) {
    items {
      boxID
      scanDateTime
      box {
        isActive
        status
        title
        notes
        boxCategoryID
      }
      locationInfo {
        locationLabel
        isActive
        latitude
        longitude
        id
        address {
          id
        }
        addressID
      }
      isFinal
      isActive
    }
  }
}

```

Response

```json
{
  "data": {
    "BoxLocationByScannedUserId": {
      "items": [
        {
          "boxID": "2020-08-A-Box-2",
          "scanDateTime": "2020-09-19T14:00:00Z",
          "box": {
            "isActive": true,
            "status": "DELIVERED",
            "title": "2",
            "notes": null,
            "boxCategoryID": "Womens Clothes-Western"
          },
          "locationInfo": {
            "locationLabel": "Saba Islamic Center",
            "isActive": true,
            "latitude": "37.4213761",
            "longitude": "-121.9605887",
            "id": "2",
            "address": {
              "id": "2"
            },
            "addressID": "2"
          },
          "isFinal": true,
          "isActive": true
        },
        {
          "boxID": "2020-08-A-Box-1",
          "scanDateTime": "2020-09-19T10:00:00Z",
          "box": {
            "isActive": true,
            "status": "DELIVERED",
            "title": "1",
            "notes": null,
            "boxCategoryID": "Womens Clothes-Western"
          },
          "locationInfo": {
            "locationLabel": "Saba Islamic Center",
            "isActive": true,
            "latitude": "37.4213761",
            "longitude": "-121.9605887",
            "id": "2",
            "address": {
              "id": "2"
            },
            "addressID": "2"
          },
          "isFinal": true,
          "isActive": true
        }
      ]
    }
  }
}
```
---
# Screenshot
![boxes by user](https://github.com/helpaidafrica/HelpAidAfrica_App/blob/master/screenshots/Figma/pg12-recent-boxes.jpg?raw=true) 
