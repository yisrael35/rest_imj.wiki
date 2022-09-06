In order to CRUD event read the docs below:
<br/>

### create a new Event

* You need to pass a token 

> **POST** http://localhost:3001/event



create an Event:
For that, you'll need to send request with the following parameters:

* Required:
> - **name (string)** event name
> - **user (string)** this is the user_id of the creator of the event
> - **from_date (string)** when the event start
> - **to_date (string)**  when the event end
* Not Required: 
> - **status: pending/approved/canceled (string)**
> - **clients(array)** array of clients uuid
> - **type: public/private/inside/photo_shot(string)**
> - **comment(string)** 
> - **budget (boolean)**
> - **check_list (boolean)**
> - **suppliers (array)** array of suppliers uuid

 ```json
{
    "name":"test the event if you want",
    "user":"ee2f3563-18b5-11ec-97b5-005056c00001",
    "from_date":"2022-01-14",
    "to_date":"2022-01-14"
}
```

### get all Events 
* You need to pass a token 

Not required:
you can also pass filters in the query:
* from_date (string-date)
* to_date (string-date)
* limit (number) defualt 30
* offset (number) defualt 0
* search (string)

example:
localhost:3001/event?from_date=2022-01-14&to_date=2022-01-14

> **GET** http://localhost:3001/event


Result:
 ```json
{
  "events": [
    {
      "id": 6,
      "uuid": "09ab84af-7b97-11ec-9b8a-005056c00001",
      "name": "test the event if you want",
      "user_id": 22,
      "from_date": "2022-01-13T22:00:00.000Z",
      "to_date": "2022-01-13T22:00:00.000Z",
      "updated_at": "2022-01-22T15:21:57.000Z",
      "created_at": "2022-01-22T15:21:57.000Z",
      "template_data_id": null,
      "status": "pending",
      "clients": null,
      "type": "public",
      "comment": null,
      "budget": null,
      "check_list": null,
      "suppliers": null
    },
    {
      "id": 5,
      "uuid": "da8b131d-7b96-11ec-9b8a-005056c00001",
      "name": "test the event if you want",
      "user_id": 22,
      "from_date": "2022-01-21T22:00:00.000Z",
      "to_date": "2022-01-21T22:00:00.000Z",
      "updated_at": "2022-01-22T15:20:38.000Z",
      "created_at": "2022-01-22T15:20:38.000Z",
      "template_data_id": null,
      "status": "pending",
      "clients": null,
      "type": "public",
      "comment": null,
      "budget": null,
      "check_list": null,
      "suppliers": null
    }
],
  "meta_data": {
    "sum_rows": 2,
    "limit": 30,
    "page": 1,
    "sum_pages": 1
  }
```

### get Event by id
* You need to pass a token 


> **GET** http://localhost:3001/event/:id


Result:
 ```json
{
  "id": 5,
  "uuid": "da8b131d-7b96-11ec-9b8a-005056c00001",
  "name": "test the event if you want",
  "user_id": 22,
  "from_date": "2022-01-21T22:00:00.000Z",
  "to_date": "2022-01-21T22:00:00.000Z",
  "updated_at": "2022-01-22T15:20:38.000Z",
  "created_at": "2022-01-22T15:20:38.000Z",
  "template_data_id": null,
  "status": "pending",
  "clients": null,
  "type": "public",
  "comment": null,
  "budget": null,
  "check_list": null,
  "suppliers": null
}
```

### update Event by id

* You need to pass a token 

> **PUT** http://localhost:3001/event/:id


update a Event 
For that, you'll need to send request with the following parameters:
all of them are not requierd but it can't be empty

> - **name (string)** event name
> - **user (string)** this is the user_id of the creator of the event
> - **from_date (string)** when the event start
> - **to_date (string)**  when the event end 
> - **status (string)**
> - **clients(array)** array of clients uuid
> - **type : public/private/inside/photo_shot(string)**
> - **comment(string)** 
> - **budget (boolean)**
> - **check_list (boolean)**
> - **suppliers (array)** array of suppliers uuid

 ```json
{
    "user":"ee2f3563-18b5-11ec-97b5-005056c00001"
}
```

### delete Event by id
* You need to pass a token 

> **DELETE** http://localhost:3001/event/:id


For that, you'll need to send request with id

Example: 
 ```json
http://localhost:3001/event/da8b131d-7b96-11ec-9b8a-005056c00001
```
