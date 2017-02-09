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
```"~@1||MacLeod Building||This is a cool place^&"```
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
  
No Response  