### Send Location
User sends current location to the server and gets location id, location name and description back.  
  
POST /nearby  

```
 Request data: 
  location = {    
    location_id,  
    location_name,     
    description
  }  
```  
  
Response format (Example):  
```"~@1MacLeod Building||This is a cool place^&"```
###  
  
### Send Review  
User sends review for current location to server.  
  
POST /review  
```
Request data: {
  review = {
    user_id,
    user_name,
    building_id,
    review
  }
```  
  
No Response data  
  
### Get Reviews  
  
GET /review
  
No Request data  
  
Response format (Example):  
```"~@review%||1||JuicyWei||I like it here||review%||2||Bobby||NO GOOD^&"```  
  
### Get Hot
  
GET /hot  
  
```
  Request data: {
    latitude,
    longitude
  }  
```  
  
Response format (Example):  
```"~@1MacLeod Building||This is a cool place^&"```  