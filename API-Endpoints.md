### Send Location
User sends current location to the server and gets location id, location name and description back.  
  
POST /nearby  
data -> user_id, latitude, longitude  
```
response: 
    location = {    
        location_id,  
        location_name,     
        description,  
        review = { review, user_id } 
    }  
```
### 