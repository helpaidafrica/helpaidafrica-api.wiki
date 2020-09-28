
# Important Rules
- Please use auto-generated Id unless specified otherwise (e.g. [Image](#Image)).
- Do not use delete operations, instead set isActive flag to false if it's available
 
---
Graph QL Schema is organized as

# Enums
- PhoneType
- BoxStatus
- ShippingStatus
- UserStatus

# Common Types
1) [Address](#Address)
2) [Image](#Image)
3) [Phone](#Phone)
4) [User](#User)

# Box Info
5) [BoxCategory](#BoxCategory)
6) [Org](#Org)
7) [Shipment](#Shipment)
8) [Box](#Box)

# Tracking related
10) [TrackingInfo](#TrackingInfo)
11) [BoxLocation](#BoxLocation)

# Misc
12) [ApiHealthCheckInfo]

---

# Address
Stores Address for an Org, and Boxes (via Location Info).

![Address](https://raw.githubusercontent.com/helpaidafrica/helpaidafrica-api/master/public/assets/img/Address.jpg)

# Image
Stores Image information. Never use delete operation on an Image. 

![Image](https://raw.githubusercontent.com/helpaidafrica/helpaidafrica-api/master/public/assets/img/Image.jpg)

## Fields
### ID
Use this naming convention

YYYYMMDD-HHmmSS-{target type name}-user_{user id}-{alt text}.{extension}

e.g. 

20200927-082845-Box-user_001-some caption goes here.JPEG

### altText
You can store alternative text if the image is not displayed.

### label
You can store caption or label for the image

### src
Make sure the source is a valid bucket URL 

### UserId
Make sure its a valid user. Use 0 (zero) if the userID is unknown.

# Phone

# API Health Info
Contains data related to API system health. Client apps should filter by the isActive flag, and pull information about API Health Status. In the result, use proceed flag 

![ApiHealthCheckInfo](https://raw.githubusercontent.com/helpaidafrica/helpaidafrica-api/master/public/assets/img/ApiHealthCheckInfo.jpg)

