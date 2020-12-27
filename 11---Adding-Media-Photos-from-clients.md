# Introduction
This wiki entry shows step by step instructions about uploading photos and other media files to helpaidafrica.org back-end. 
This page is intended for client application developers who use react, react-native, or expo. 

# Pre-requisite steps

## 1) Include amplify libraries 
Include amplify libraries inside your react-native/expo project 

```sh
npm install -g @aws-amplify/cli
npm install aws-amplify aws-amplify-react-native @react-native-community/netinfo

```

Use the below link to get started:

https://docs.amplify.aws/start/q/integration/react-native

# 2) Get credentials to access the API
Credentials are stored inside "aws-exports.js". This file is how your client application is able to connect with the helpaidafrica API backend. 

Please place aws-exports.js in the src directory. 

```javascript
import aws_exports from "./aws-exports";
```


**CAUTION**: Please **do not** commit this file to source code. Use an environment variable to read contents of this file and include them in your build step. For example

```yaml
version: 1
frontend:
  phases:
    preBuild:
      commands:
        - npm ci
    build:
      commands:
        - echo $secretfile > ./src/aws-exports.js
        - npm run build
  artifacts:
    baseDirectory: build
    files:
      - '**/*'
  cache:
    paths:
      - node_modules/**/*

```

---

## 3) Include haa-api graphQL types 
All haa-api GraphQL statements (queries, mutations, and subscriptions) are generated for you so that you don’t have to hand-code them. 

First, download and copy the [graphQL](https://github.com/helpaidafrica/helpaidafrica-TrackApp/tree/dev/src/graphql) folder locally

Then include the relevant files inside your app.js or client component file.


For your reference, GraphQL schema is located [here](https://github.com/helpaidafrica/helpaidafrica-api/blob/master/haa-api/amplify/backend/api/haaapi/schema.graphql).

---

## Uploading Photos 

Steps are:

### 1) Upload photo to s3 

Use below naming convention for the file 
```
<Current datetime in iso 8601 format>-uuid-<filename>.<file extension>
```

```javascript
   function get_file_name(file_name) {
      return new Date().toISOString() + " - " + uuid() + "-" + file_name;
   }

   async function upload_to_s3(s3_path, file) {
      const { key } = await Storage.put(s3_path, file);
      return key;
   }

    console.log("Uploading photos for Box: " + box_id);
    const s3_path = get_file_name(formData.image);
    await upload_to_s3(s3_path, formData.file);

```

### 2) Create Image record 
Add a new record in the Image table, with the following information 

 - ImageID: this should be unique and use below format 
```
    <box id>-<label or friendly name>-uuid
```
 - src:
    s3_path from step 1
 - label: 
    <label or friendly name>
 - altText:
    <label or friendly name>
 - userID: 
ID of the user uploading the image. userID must exist in the User table. If you don't have it, hard-code it to "1" for now.
 - isActive: 
hard-coded to True
 - dateAdded:
   <Current datetime in iso 8601 format>

```javascript
   // add image
    const new_image_id = box_id + "-" + formData.label + "-" + uuid();
    const image_input = {
      id: new_image_id,
      src: s3_path,
      label: formData.label,
      altText: formData.label,
      userID: "1", // TODO: replace with logged-in user
      isActive: true,
      dateAdded: new Date().toISOString(),
    };

    const newImage = await API.graphql({
      query: createImageMutation,
      variables: { input: image_input },
    });
```


### 3) Update Box record 
Update the Box record with the newly created "imageID" in the previous step. 

```javascript 
     const box_input = {
        id: box_id,
        imageID: new_image_id,
      };
      const updateBox = await API.graphql({
        query: updateBoxMutation,
        variables: { input: box_input },
      });
```

---

## Downloading Photos 

Step are:

### Get the s3 path 

Use below graphQL query

```graphQL
query GetBoxImage {
  getBox(id: "2020-08-B-Box-S77") {
    id
    imageID
    image {
      src
      thumbnail_src
      label
      isActive
      dateAdded
      userID
    }
  }
}

```

Result 

```json
{
  "data": {
    "getBox": {
      "id": "2020-08-B-Box-S77",
      "imageID": "2020-08-B-Box-S77-add image label-cd3b6789-9aba-4d56-a76a-40c82eaf5486",
      "image": {
        "src": "2020-12-27T09:47:29.298Z - c5660396-8b26-4736-8d52-1cef851f731f-box1.jpeg",
        "thumbnail_src": null,
        "label": "add image label",
        "isActive": true,
        "dateAdded": "2020-12-27T09:47:29.808Z",
        "userID": "1"
      }
    }
  }
}
```

### Get image from s3 

Retrieve a time-sensitive URL link from S3 (link expires in 15 minutes). This link cannot be used past the specified expiration date of the URL.

```javascript
const image = await Storage.get(s3_path);
```

---

# Reference

## Sample Application - HAA Box Tracker
Visit [HAA Box Tracker](https://dev.track.helpaidafrica.org/) to see an example of uploading/download Box Photos. Source code is located [here](https://github.com/helpaidafrica/helpaidafrica-TrackApp/blob/dev/src/App.js).

![Screeshot](https://github.com/helpaidafrica/helpaidafrica-api/blob/master/public/assets/img/haa-track-homepage-screenshot.jpg?raw=true) 

---

## AWS Workshop - Managing Photos
https://amplify-workshop.go-aws.com/60_managing_photos.html