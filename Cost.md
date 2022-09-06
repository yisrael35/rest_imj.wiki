# Cost
CRUD actions for costs in IMJ:
<br/>

### create a new cost

* You need to pass a token 

> **POST** http://localhost:3001/cost


Example: 
 ```json
http://localhost:3001/cost
```


create a new user 
For that, you'll need to send request with the following parameters:

> - **event_id OR bid_id**
You don't need to pass bid_id and event_id both, just one
> - **costs (array)**
In costs: will be an object with the following format:
**description (string)**
**amount (number)**
**unit_cost (number)**
**total_cost (number)**
**discount (number)**
**comment (string)** mendatory
 ```json
{
 "costs": 
  [
   { 
    "description":"y555333@gmail.com",
    "amount":"01",
    "unit_cost":"02",
    "total_cost":"0",
    "comment":"04",
    "discount":"05"
   },
   { 
    "description":"y@5555gmail.com",
    "amount":"15",
    "unit_cost":"25",
    "total_cost":"53",
    "comment":"45",
    "discount":"55"}
 ],
  "bid_id":"324324234"
}
```

### get all costs 
* You need to pass a token 

> **GET** http://localhost:3001/cost


Result:
 ```json
[
  {
    "id": 1,
    "event_id": null,
    "bid_id": 3,
    "description": "4",
    "amount": 5,
    "unit_cost": 6,
    "total_cost": 7,
    "discount": 8,
    "comment": "9"
  },
  {
    "id": 2,
    "event_id": null,
    "bid_id": 7,
    "description": "tables",
    "amount": 4,
    "unit_cost": 2,
    "total_cost": 8,
    "discount": 3,
    "comment": ""
  },
]
```

### get cost by id
* You need to pass a token 


> **GET** http://localhost:3001/cost/:id


Result:
 ```json
{
  "id": 1,
  "event_id": null,
  "bid_id": 3,
  "description": "4",
  "amount": 5,
  "unit_cost": 6,
  "total_cost": 7,
  "discount": 8,
  "comment": "9"
}
```

### update cost by id

* You need to pass a token 

> **PUT** http://localhost:3001/cost/:id


update a cost 
For that, you'll need to send request with the following parameters:
all of them are not requierd but it can't be empty

> - **description (string)**
> - **amount (number)**
> - **unit_cost (number)**
> - **total_cost (number)**
> - **discount (number)**
> - **comment (string)** mendatory

 ```json
{ 
    "description":"y555333@gmail.com",
    "amount":"01",
    "unit_cost":"02",
    "total_cost":"0",
    "comment":"04",
    "discount":"05"
}
```

### delete cost by id
* You need to pass a token 

> **DELETE** http://localhost:3001/cost/:id


For that, you'll need to send request with id

Example: 
 ```json
http://localhost:3001/cost/4
```
