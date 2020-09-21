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
# add image for the destination (not specific to the box). let's assume the ID returned is tracking info image id which will be used later
mutation addTrackingInfoImage($userID: ID = "1") {
  createImage(input: {userID: $userID, altTex: "image_saba.jpb", src: "https://bucket/foo.jpg"}) {
    id
    altTex
    src
  }
}

# add image for box 1. let's assume the ID returned is box_1_location_image_id which will be used later
mutation addBoxImage($userID: ID = "1") {
  createImage(input: {userID: $userID, altTex: "image_box_2020-08-A-Box-1-saba.jpb", src: "https://bucket/foo.jpg"}) {
    id
    altTex
    src
  }
}
```

## step 2: create tracking info record
```graphql

# step 2: create tracking info record
mutation createTrackingInfo(
    $userID: ID = "1", $isActive: Boolean = true, $Notes: String = "some notes",
    $imageID: ID = "d417de7d-1042-4c86-b77d-60b96f09fb47") {
  createTrackingInfo(input: {
    isActive: $isActive, 
    timeOfDelivery: "2020-09-21T00:00:00Z", 
    userID: $userID, notes: $Notes, 
    id: "1", 
    imageID: $imageID
    }) {
      id
      isActive
      timeOfDelivery
      userID
      image { id src user { id name}}
      notes
      createdAt
  }
}

```
Response

```json
{
  "data": {
    "createTrackingInfo": {
      "id": "1",
      "isActive": true,
      "timeOfDelivery": "2020-09-21T00:00:00Z",
      "userID": "1",
      "image": {
        "id": "d417de7d-1042-4c86-b77d-60b96f09fb47",
        "src": "https://bucket/foo.jpg",
        "user": {
          "id": "1",
          "name": "user 1"
        }
      },
      "notes": "some notes",
      "createdAt": "2020-09-21T04:36:40.489Z"
    }
  }
}
```

## step 3: add Boxes to tracking info 
Add Box 1 for the tracking info. Note that box 1 has an image.

```graphql

mutation Track_Box_1 (
  $trackingInfoID: ID = "1",
  $userID: ID = "1", 
  $locationInfoID: ID = "2", 
  $isFinal: Boolean = true, 
  $isActive: Boolean = true,
  $boxID: ID = "2020-08-A-Box-1",
  $boxTrackingImageId: ID = "box_1_tracking_image_id",
  $status: BoxStatus = DELIVERED,
  $scan_date: AWSDateTime = "2020-09-19T00:00:00Z"
  ) {

    # add tracking location for box 1 
    track_box_1 : createBoxLocation
    (input: {
      boxID: $boxID, 
      isActive: $isActive, 
      isFinal: $isFinal, 
      locationInfoID: $locationInfoID, 
      trackingInfoID: $trackingInfoID, 
      scannedByUserID: $userID, 
      imageID: $boxTrackingImageId,
      scanDateTime:$scan_date
    })
    { boxID    isActive    trackingInfoID scanDateTime scannedByUserID}

    # update box 1 status 
    update_boxstatus: updateBox(input: { 
      status: $status, 
      id: $boxID
    }) 
    { id isActive status }
}


```

Response

```json
{
  "data": {
    "track_box_1": {
      "boxID": "2020-08-A-Box-1",
      "isActive": true,
      "trackingInfoID": "1"
    },
    "update_boxstatus": {
      "id": "2020-08-A-Box-1",
      "isActive": true,
      "status": "DELIVERED"
    }
  }
}

```

Add Box 2 for the same tracking info and location Info Id. Note that box 2 has unknown image ID of 0. 
```graphql

mutation Track_Box_2 (
  $trackingInfoID: ID = "1",
  $userID: ID = "1", 
  $locationInfoID: ID = "2", 
  $isFinal: Boolean = true, 
  $isActive: Boolean = true,
  $boxID: ID = "2020-08-A-Box-2",
  $status: BoxStatus = DELIVERED ,
  $scan_date: AWSDateTime = "2020-09-19T00:00:00Z"  
  ) {

    # add tracking location for box 2
    track_box_2 : createBoxLocation
    (input: {
      boxID: $boxID, 
      isActive: $isActive, 
      isFinal: $isFinal, 
      locationInfoID: $locationInfoID, 
      trackingInfoID: $trackingInfoID, 
      scannedByUserID: $userID,
      scanDateTime:$scan_date
      imageID: "0" # unknown image
    })
    { boxID    isActive    trackingInfoID  scanDateTime scannedByUserID}

    # update box 2 status 
    update_boxstatus: updateBox(input: { 
      status: $status, 
      id: $boxID
    }) 
    { id isActive status }
}

```

Response

```json
{
  "data": {
    "track_box_2": {
      "boxID": "2020-08-A-Box-2",
      "isActive": true,
      "trackingInfoID": "1",
      "scanDateTime": "2020-09-19T00:00:00Z",
      "scannedByUserID": "1"
    },
    "update_boxstatus": {
      "id": "2020-08-A-Box-2",
      "isActive": true,
      "status": "DELIVERED"
    }
  }
}

```
