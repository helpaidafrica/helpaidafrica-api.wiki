Welcome to the helpaidafrica-api wiki!

# Query: List Box categories (limit to 5 results)

```graphql
query MyQuery {
  listBoxCategorys(limit: 5) {
    items {
      id
      
    }
  }
}

```

Response

```json
{
  "data": {
    "listBoxCategorys": {
      "items": [
        {
          "id": "Bedding-Blankets"
        },
        {
          "id": "Bags/ Purses"
        },
        {
          "id": "Mens Clothes-Western"
        },
        {
          "id": "Bedding-Pillows/ Cushions"
        },
        {
          "id": "Mens Clothes-Socks"
        }
      ]
    }
  }
}
```
# Query: Search Boxes by a Category

```graphql
query MyQuery {
  BoxByCategory(boxCategoryID: "Mens Clothes-Eastern") {
    items {
      id
      orgID
      title
      contents
    }
  }
}
```
Response

```json
{
  "data": {
    "BoxByCategory": {
      "items": [
        {
          "id": "2020-08-A-Box-285",
          "orgID": "0",
          "title": "285",
          "contents": "Mens Clothes-Eastern [88.0]"
        },
        {
          "id": "2020-08-B-Box-S62",
          "orgID": "0",
          "title": "S62",
          "contents": "Mens Clothes-Eastern"
        },
        {
          "id": "2020-08-A-Box-33",
          "orgID": "0",
          "title": "33",
          "contents": "Mens Clothes-Eastern [110.0]"
        },
        {
          "id": "2020-08-A-Box-172",
          "orgID": "0",
          "title": "172",
          "contents": "Mens Clothes-Eastern [60.0]"
        }
      ]
    }
  }
}
```


---
# Query: Get Box Info by box Title

```graphql
query MyQuery {
  BoxByTitle(title: "C124") {
    items {
      id
      status
      qrCode
      title
    }
  }
}
```

Response
```json
{
  "data": {
    "BoxByTitle": {
      "items": [
        {
          "id": "2020-08-A-Box-C124",
          "status": "NEW",
          "qrCode": "https://track.helpaidafrica.org/where-is-my-donation-box?id=2020-08-A-Box-C124",
          "title": "C124"
        }
      ]
    }
  }
}
```
---

---
# Query: Get Box Info by QR Code

```graphql
query MyQuery {
  BoxByQRCode(qrCode: "https://track.helpaidafrica.org/where-is-my-donation-box?id=2020-08-A-Box-C124") {
    items {
      id
      status
      qrCode
      title
    }
  }
}


```

Response
```json
{
  "data": {
    "BoxByQRCode": {
      "items": [
        {
          "id": "2020-08-A-Box-C124",
          "status": "NEW",
          "qrCode": "https://track.helpaidafrica.org/where-is-my-donation-box?id=2020-08-A-Box-C124",
          "title": "C124"
        }
      ]
    }
  }
}
```
