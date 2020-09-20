Welcome to the helpaidafrica-api wiki!

# List 5 Box categories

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
# Search Boxes by a Category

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
