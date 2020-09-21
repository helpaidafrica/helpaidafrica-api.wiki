***
# Purpose
Create a new user account

# Data on the screen
- user full name (Syed Mohammad Bin Ali)
- email (s.mhd726@)
- new password (note: we don't store your actual password)

# Screenshot
![User Profile](https://github.com/helpaidafrica/HelpAidAfrica_App/blob/master/screenshots/Figma/pg4-user-profile.jpg?raw=true) 

# Mutation: Register new user

```graphql
mutation RegsiterNewUser {
  createUser(input: {id: "user@example.com", hashedSecret: "hashedsecret", isActive: true, name: "Syed", notes: "", orgID: "0", rank: 20, status: ACTIVE}) {
    id
    name
  }
}

```

Response
```
{
  "data": {
    "createUser": {
      "id": "user@example.com",
      "name": "Syed"
    }
  }
}
```