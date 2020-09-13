# 1 - API Usage - Gate Keeper Screen

## Screenshot
![gatekeeper](https://github.com/helpaidafrica/HelpAidAfrica_App/raw/master/screenshots/pg1-gatekeeper.jpg) 

## 1.1  getAppHealthCheck

### Purpose
Query returns health status of the app along with proceed flag. APP Status can be 
 - UP 
 - DOWN

> **Important:** _Please display the data entry form only if proceed flag is set to 1._

***

```graphql
query AppHealthCheck {
  getApphealthCheckInfo {
   id
   status
   proceed
   message
  }
}
```

## Success Result - getApphealthCheckInfo
If the application is up, a success response is returned

```json
{
  "data": {
    "getApphealthCheckInfo": {
     "id": "5aaa534f4bb1de07cb6d73ae", 
     "appStatus": "UP", 
     "proceed": 1,
     "message": "APP status is healthy"
   }
  }
}
```
## Failed Result - getApphealthCheckInfo
If the APP is down for maintenance
```json
{
  "data": {
    "getApphealthCheckInfo": {
     "id": "9aaahydf4bb1de07cb6d73ae", 
     "appStatus": "DOWN", 
     "proceed": 0,
     "message": "APP is down for maintenance."
   }
  }
}
```

***
## 1.2)  addGateKeeperValidationInfo 

### Purpose
This mutation validates client gate keeper code based on following conditions
- App is up and gate keeper code is valid. 
- Client IP address is not blocked. Client IP Address can be blocked if there are too many un-successful gatekeeper codes supplied from the client. In this case, app may refuse, control or delay access to services.

Along with gate keeper code, you also need to supply the IP Address of the client using the app.

> **Important:** _Please proceed to next screen only if proceed flag is set to 1._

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
If the IP Address is not black-listed AND the application is up, a success response is returned


```json
{
  "data": {
    "addGateKeeperValidationInfo ": {
      "id": "5hty534f4bb1de07cb6d73ae",
      "proceed": 1,
      "message": ""
    }
  }
}

```

## Failed Result - getGateKeeperInfo 
If the IP Address is blocked 

```json
{
  "data": {
    "addGateKeeperValidationInfo ": {
      "id": "5hty534f4bb1de07cb6d73ae",
      "proceed": 0,
      "message": "Please contact HelpAidAfrica (helpaidafrica.org/contact-us) to resolve an issue with your account."
    }
  }
}

```
