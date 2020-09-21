***
# Purpose
Allows a user to pick a donation box. A donation box can be picked either by entering a QR Code or manual entry. 

# Data displayed on the screen
Screen needs to validate the donation box. If the box is valid, [Add box] button is enabled. 
 
QR Code should be pre-configured in the Box table. 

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

---
# Screenshot
![Add box](https://github.com/helpaidafrica/HelpAidAfrica_App/blob/master/screenshots/Figma/pg10-add-qr-code.jpg?raw=true) 
