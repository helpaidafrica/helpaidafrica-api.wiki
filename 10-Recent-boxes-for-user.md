***
# Purpose
Displays recent boxes entered by the user

# Data displayed on the screen
A list of donation box ids, content, delivery status, location.
 
---
# Query: Get List of Boxes by user
Please make sure to filter out in-active data based on isActive flag

```graphql
query BoxByUserId {
  
  BoxUsersByUserId(userID: "1", filter: {isActive: {eq: true}}) {
    items {
      boxID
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
    }
  }
}

```

Response

```json
{
  "data": {
    "BoxUsersByUserId": {
      "items": [
        {
          "boxID": "2020-08-A-Box-1",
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
          }
        },
        {
          "boxID": "2020-08-A-Box-2",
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
          }
        }
      ]
    }
  }
}
```
---
# Screenshot
![boxes by user](https://github.com/helpaidafrica/HelpAidAfrica_App/blob/master/screenshots/Figma/pg12-recent-boxes.jpg?raw=true) 
