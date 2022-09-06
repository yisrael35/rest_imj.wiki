CRUD actions for loations:
<br/>

### create a new location

* You need to pass a token 

> **POST** http://localhost:3001/location



create a location:
For that, you'll need to send request with the following parameters:

> - **name_en (string)**
> - **name_he (string  in hebrew )**
> - **mapping (string)**

 ```json
{
   "name_en":"Lobi",
   "name_he":"לובי",
   "mapping":"Near the entrance of IMJ"
}
```

### get all locations 
* You need to pass a token 

> **GET** http://localhost:3001/location


Result:
 ```json
[
  {
    "id": 3,
    "name_en": "Lobi",
    "name_he": "בדיקה1",
    "mapping": "Near the entrance"
  },
  {
    "id": 4,
    "name_en": "Lobi",
    "name_he": "בדיקה",
    "mapping": "Near the entrance"
  }
]
```

### get location by id
* You need to pass a token 


> **GET** http://localhost:3001/location/:id


Result:
 ```json
{
  "id": 3,
  "name_en": "Lobi",
  "name_he": "בדיקה 2",
  "mapping": "Near the entrance"
}
```

### update location by id

* You need to pass a token 

> **PUT** http://localhost:3001/location/:id


update a location 
For that, you'll need to send request with the following parameters:
all of them are not requierd but it can't be empty

> - **name_en (string)**
> - **name_he (string in hebrew )**
> - **mapping (string)**

 ```json
{
    "name_en":"Confrence room",
    "name_he":"חדר כינוסים",
    "mapping":"At the first floor near the elevator."
}
```

### delete location by id
* You need to pass a token 

> **DELETE** http://localhost:3001/location/:id


For that, you'll need to send request with id

Example: 
 ```json
http://localhost:3001/location/4
```
