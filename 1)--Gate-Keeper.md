# 1.1) getApiHealthCheck
## Purpose
Query returns health status of the API (UP|DOWN) along with proceed flag. 

> **Important:** _Please display the data entry form ONLY IF proceed flag is set to true._

***

```graphql
query ApiHealthCheck {
  getApihealthCheckInfo {
   apiHealthStatus
   proceed
   message
  }
}
```

## Success Result - getApihealthCheckInfo
If the API is up, a success response is returned

```json
{
  "data": {
    "getApihealthCheckInfo": {
     "apiHealthStatus": "UP", 
     "proceed": true,
     "message": "API status is healthy. All other systems are fully operational."
   }
  }
}
```
## Failed Result - getApihealthCheckInfo
If the API is down 
```json
{
  "data": {
    "getApihealthCheckInfo": {
     "apiHealthStatus": "DOWN", 
     "proceed": false,
     "message": "API is down. Please retry in N minutes."
   }
  }
}
```

***
# 1.2)  addGateKeeperValidationInfo 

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

