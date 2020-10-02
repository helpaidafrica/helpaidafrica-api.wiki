***
# Purpose
- a) Displays tracking info by delivery Destination
- b) Provide Navigation Links to
  - Add a destination (delivery location)
  - add a donation box for the destination (selected in the previous step)
  - add a delivery photo
  - add/edit Notes
- c) Submit tracking info

# Data displayed on the screen
Tracking info for a destination, such as 
- Destination name
- Destination location
- Total boxes delivered (for the destination)
- Total photos (for the destination)
- Notes

# Script location

[GraphQL Script](https://github.com/helpaidafrica/helpaidafrica-api/blob/master/public/GraphQL/wiki/06%20Add%20or%20Edit%20Tracking%20Info.graphql)

---
# Screenshot
![Add Tracking info](https://github.com/helpaidafrica/HelpAidAfrica_App/blob/master/screenshots/Figma/pg7-addtrackinginfo.jpg?raw=true) 

---
# Query: Display tracking info (filter by destination location)
Provide a destination location, display below data
- Destination label
- Destination location (lat/long, name)
- total boxes
- total delivery photos 
  
---
# Add photos
Upload the delivery photo to a publicly accessible URL (e.g AWS S3 bucket) and save the URL.

# Mutation: Submit Box tracking info

Tracking info includes
- Time of delivery
- Destination label
- Destination location (lat/long)
- List of box ids (along with their box status, photos URLs, and optional notes)
- List of delivery photos (for the destination)
- Notes

## step 1: add images
```graphql
# add image for the tracking info 
mutation addTrackingInfoImage($userID: ID = "1") {
  createImage(input: {
    userID: $userID, 
    label: "tracking info image 3", 
    altText: "tracking info image 3", 
    isActive: true,
    dateAdded: "2020-09-21T00:00:00Z",
    src: "https://bucket/foo.jpg"}) {
    id
    altText
    src
    label
    dateAdded
  }
}

# add image for box 1. 

mutation addTrackingInfoImage($userID: ID = "1") {
  createImage(input: {
    userID: $userID, 
    label: "box image 1", 
    altText: "box image 1", 
    isActive: true,
    dateAdded: "2020-09-21T00:00:00Z",
    src: "https://bucket/foo.jpg"}) {
    id
    altText
    src
    label
    dateAdded
  }
}
```

## step 2: create tracking info record
```graphql

# step 2: create tracking info record
mutation createTrackingInfo(
    $userID: ID = "1", $isActive: Boolean = true, 
    $Notes: String = "some notes",
    $imageID: ID = "0") {
  createTrackingInfo(input: {
    isActive: $isActive, 
    timeOfDelivery: "2020-09-21T00:00:00Z", 
    userID: $userID, notes: $Notes, 
    imageID: $imageID
    }) {
    id
    isActive
    timeOfDelivery
    userID
  }
}

```
Response

```json
{
  "data": {
    "createTrackingInfo": {
      "id": "e9739103-c69e-4eda-8a1a-c8c9fcab032d",
      "isActive": true,
      "timeOfDelivery": "2020-09-21T00:00:00Z",
      "userID": "1"
    }
  }
}
```
## step 3: Create Location Info for current location and destination
```graphql
mutation create_LocationInfo_currentLocation
 {
 create_LocationInfo_currentLocation: createLocationInfo(input: {
    isActive: true, 
    locationLabel: "this is the user current location", 
    latitude: 0, longitude: 0, addressID: "0"}) {
    id
    isActive
    latitude
    locationLabel
  }
}

# optionally, create location Info for destination location. 
# If lat/long/address are unknown, just enter label user has provided
mutation create_LocationInfo_destination
 {
 create_LocationInfo_destinationLocation: createLocationInfo(input: {
    isActive: true, 
    locationLabel: "this is the destination location", 
    latitude: 0, longitude: 0, addressID: "0"}) {
    id
    isActive
    latitude
    locationLabel
  }
}

```

## step 4: add Boxes to tracking info 

```graphql

mutation Track_Multiple_Boxes (
  $trackingInfoID: ID = "1",
  $userID: ID = "1", 
  $locationInfoID: ID = "2", 
  $destinationLocationInfoID: ID = "3", 
  $scanDateTime: AWSDateTime = "2020-09-21T00:00:00Z"
  ) {

    # add tracking location for box 1 
    track_box_1 : createBoxLocation
    (input: {
      isActive: true, 
      locationInfoID: $locationInfoID, 
      trackingInfoID: $trackingInfoID, 
      destinationLocationInfoID: $destinationLocationInfoID,
      imageID: "0",       
      boxID: "2020-08-A-Box-1", 
      boxStatus: DELIVERED,
      scanDateTime: $scanDateTime,
      scannedByUserID: $userID 
    }
    )
    {id trackingInfoID boxID boxStatus scanDateTime scannedByUserID}
  
    # add tracking location for box 2
    track_box_2 : createBoxLocation
    (input: {
      isActive: true, 
      locationInfoID: $locationInfoID, 
      trackingInfoID: $trackingInfoID, 
      destinationLocationInfoID: $destinationLocationInfoID,
      imageID: "0", 
      boxID: "2020-08-A-Box-2", 
      boxStatus: LOST,
      scanDateTime: $scanDateTime,
      scannedByUserID: $userID 
    }
    )
    {id trackingInfoID boxID boxStatus scanDateTime scannedByUserID}
}


```

Response

```json
{
  "data": {
    "track_box_1": {
      "id": "83a9afc5-2889-43dc-b991-41fdfec02e6c",
      "trackingInfoID": "1",
      "boxID": "2020-08-A-Box-1",
      "boxStatus": "DELIVERED",
      "scanDateTime": "2020-09-21T00:00:00Z",
      "scannedByUserID": "1"
    },
    "track_box_2": {
      "id": "2c5cdc2c-8690-43a5-8920-60cdec6b9ba8",
      "trackingInfoID": "1",
      "boxID": "2020-08-A-Box-2",
      "boxStatus": "LOST",
      "scanDateTime": "2020-09-21T00:00:00Z",
      "scannedByUserID": "1"
    }
  }
}

```

# step 5: Update Box Status 

```graphql
mutation UpdateBoxStatus {
  updateBox_1: updateBox(input: {id: "2020-08-A-Box-1", status: DELIVERED})    {    id     isActive     status}
  updateBox_2: updateBox(input: {id: "2020-08-A-Box-2", status: LOST})    {    id     isActive     status}
}

```

Response 

```json
{
  "data": {
    "updateBox_1": {
      "id": "2020-08-A-Box-1",
      "isActive": true,
      "status": "DELIVERED"
    },
    "updateBox_2": {
      "id": "2020-08-A-Box-2",
      "isActive": true,
      "status": "LOST"
    }
  }
}
```
