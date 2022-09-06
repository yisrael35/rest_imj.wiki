CRUD actions for event_type table:
<br/>

### create a new event_type

* You need to pass a token 

> **POST** http://localhost:3001/event_type



create a new event_type 
For that, you'll need to send request with the following parameters:

> - **name (string)**
> - **language (string)**
> - **content (string)**
> - **fields (json)**


 ```json
{
   "name":"Isac Levi",
   "language":"english",
   "content":"content",
   "fields":{ "first param":"Isac", "second param":"1500 shekels" }
}
```

### get all event_type rows 
* You need to pass a token 

> **GET** http://localhost:3001/event_type


Result:
 ```json
[
  {
    "id": 1,
    "name": "פרטי",
    "language": null,
    "content": null,
    "fields": null
  },
  {
    "id": 3,
    "name": "YALA",
    "language": "language",
    "content": "Near the entdddrance",
    "fields": "{\"name\": \"N\A\", \"year\": \"N\A\"}"
  },
  {
    "id": 4,
    "name": "ציבורי",
    "language": null,
    "content": null,
    "fields": null
  },
  {
    "id": 5,
    "name": "קהל רחב.מזומנים בלבד",
    "language": null,
    "content": null,
    "fields": null
  }
]
```

### get event_type by id
* You need to pass a token 


> **GET** http://localhost:3001/event_type/:id


Result:
 ```json
  {
    "id": 3,
    "name": "YALA",
    "language": "language",
    "content": "Near the entdddrance",
    "fields": "{\"name\": \"N\A\", \"year\": \"N\A\"}"
  }
```

### update event_type by id

* You need to pass a token 

> **PUT** http://localhost:3001/event_type/:id


update a event_type 
For that, you'll need to send request with the following parameters:
(all of them are not requierd but the request can't be empty)

> - **name (string)**
> - **language (string)**
> - **content (string)**
> - **fields (json)**

 ```json
  {
    "id": 3,
    "name": "Gal",
    "language": "english"    
  }
```

### delete event_type by id
* You need to pass a token 

> **DELETE** http://localhost:3001/event_type/:id


For that, you'll need to send request with id

Example: 
 ```json
http://localhost:3001/event_type/4
```
