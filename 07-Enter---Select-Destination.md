***
# Purpose
Search a destination by name (matching results that start with search). 

# Data displayed on the screen
Displays a list of destination results
- destination name
- destination location (address, city, province/state, lat/long)
 
---
# Query: Search destination by name

```graphql

query SearchDestinationByName {
  listLocationInfos(filter: {locationLabel: {beginsWith: "Golden"}, isActive: {eq: true}}) {
    items {
      locationLabel
      id
      isActive
      latitude
      longitude
      plusCode
      addressID
      address {
        id
        addressLine1
        addressLine2
        label
        city
        state
        province
        country
        zipCode
      }
      notes
    }
  }
}

```

Response

```json

{
  "data": {
    "listLocationInfos": {
      "items": [
        {
          "locationLabel": "Golden Gate Park (Landmark)",
          "id": "1",
          "isActive": true,
          "latitude": "37.7694208",
          "longitude": "-122.4884025",
          "plusCode": "QG97+QG Daly City, California",
          "addressID": "1",
          "address": {
            "id": "1",
            "addressLine1": "Golden Gate Park",
            "addressLine2": "",
            "label": "Golden Gate Park",
            "city": "San Francisco",
            "state": "CA",
            "province": "",
            "country": "USA",
            "zipCode": "94121"
          },
          "notes": "Golden Gate Park, located in San Francisco, California, United States, is a large urban park consisting of 1,017 acres of public grounds. It is administered by the San Francisco Recreation & Parks Department, which began in 1871 to oversee the development of Golden Gate Park."
        }
      ]
    }
  }
}

```
---
# Screenshot
![Enter destination](https://github.com/helpaidafrica/HelpAidAfrica_App/blob/master/screenshots/Figma/pg8-enter-destination.jpg?raw=true) 
---
![Select destination](https://github.com/helpaidafrica/HelpAidAfrica_App/blob/master/screenshots/Figma/pg9-search-destination.jpg?raw=true) 

