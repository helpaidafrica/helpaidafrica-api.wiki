
***
# 1)  addGateKeeperValidationInfo 

## Purpose
This mutation validates client gate keeper code based on following conditions
- API is up, AND
- Gate keeper code is valid, AND
- Client is not blocked. In this case, app may refuse, control, or delay access to services.

Client can be blocked if 
- there are too many un-successful attempts, or 
- IP address is black-listed.

> **Important:** _Please proceed to next screen ONLY IF proceed flag is set to true._

***

```graphql
mutation createGateKeeperValidationInfo {
  addGateKeeperValidationInfo (clientIPAddress: "127.0.0.1", code: "0000") {
    id
    proceed
    message
  }
 }
```

## Success Result - getGateKeeperInfo 

```json
{
  "data": {
    "addGateKeeperValidationInfo ": {
      "id": "5hty534f4bb1de07cb6d73ae",
      "proceed": true,
      "message": ""
    }
  }
}

```

## Failed Result - getGateKeeperInfo 

```json
{
  "data": {
    "addGateKeeperValidationInfo ": {
      "id": "5hty534f4bb1de07cb6d73ae",
      "proceed": false,
      "message": "Client Access is blocked."
    }
  }
}
```

***

# Screenshot
![gatekeeper](https://github.com/helpaidafrica/HelpAidAfrica_App/raw/master/screenshots/pg1-gatekeeper.jpg) 

