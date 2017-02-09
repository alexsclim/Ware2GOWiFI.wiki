### Send Location
User sends current location to the server and gets location id, location name and description back.  
  
POST /nearby  
data -> user_id, latitude, longitude  
```
response data: 
  location = {    
    location_id,  
    location_name,     
        description
  }  
```  
  
Actual format (Ex):  
```"~@1||MacLeod Building||This is a cool place^&"```
###  
  
### Send Review  
User sends review for current location to server.  
  
POST /review  
data -> user_id, building_id, review  
```
response data: {
  