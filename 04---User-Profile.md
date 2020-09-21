***
# Purpose
a) Display user profile information
b) Allow a user to change their password

# Data displayed on the screen
- user full name (Syed Mohammad Bin Ali)
- email (s.mhd726@)
- new password (note: we don't store your actual password)

---
# Query: Display user profile information
```graphql
query MyQuery {
  getUser(id: "1") {
    id
    image {
      src
    }
    isActive
    name
    status
    rank
  }
}
```
Response
```json
{
  "data": {
    "getUser": {
      "id": "1",
      "image": null,
      "isActive": true,
      "name": "user 1",
      "status": "ACTIVE",
      "rank": 0
    }
  }
}
```

---
# Mutation: Change user password

```graphql

mutation ChangePassword {
  updateUser(input: {id: "1", hashedSecret: "hasedpasswrd"}) {
    isActive
    name
    id
  }
}

```

Response
```
{
  "data": {
    "updateUser": {
      "isActive": true,
      "name": "user 1",
      "id": "1"
    }
  }
}
```
---
# Screenshot
![User Profile](https://github.com/helpaidafrica/HelpAidAfrica_App/blob/master/screenshots/Figma/pg4-user-profile.jpg?raw=true) 
