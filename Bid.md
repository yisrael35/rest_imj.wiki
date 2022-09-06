
## Bid
### create a new Bid
 

* You need to pass a token 

> **POST** http://localhost:3001/bid


create a new Bid 
For that, you'll need to send request with the following parameters:

> - **bid_num (number)**
> - **event_type (number)** this is event_type_id
> - **location (number)** this is location_id
> - **user (number)** this is user_id
> - **event_date (timestamp)**  2021-10-10
> - **event_comment (string)** not requeird
> - **client_id (string)** 
> - **event_name (string)** 
> - **max_participants (number)** 
> - **min_participants (number)** 
> - **total_b_discount (number)** 
> - **total_a_discount (number)** 
> - **total_discount (number)** 
> - **currency (enum)** 'nis'/'usd'
> - **status (enum)** 'draft'/'sent'/'approved'
> - **schedule_event (array)** [{ "start_time": "", "end_time":"", "activity_description": "" }]
> - **costs (array)**  [{ "description": "", "amount": "", "unit_cost": "", "total_cost": "", "discount":"", 	"comment": "" }]


```json
{
    "bid": {
        "bid_num": "12345678",
        "event_type": "1",
        "location": "1",
        "user": "1e236f85-1312-11ec-97b5-005056c00001",
        "event_date": "2021-10-16",
        "event_comment": "2021-10-16",
        "client_id": "1e236f25-1312-11ec-97b5-005056c00001",
        "event_name": "intel",
        "max_participants": "500",
        "min_participants": "0",
        "total_b_discount": "1600",
        "total_a_discount": "1500",
        "total_discount": "100",
        "currency": "nis",
        "status": "approved"
    },
    "schedule_event":[{ "start_time": "7:00:00", "end_time":"10:00:30", "activity_description": "3" }
    ],
    "costs": [{ "description": "4", "amount": "5", "unit_cost": "6", "total_cost": "7", "discount":"8", "comment": "9" }]
}
```

### get all Bids 
* You need to pass a token 

You can also pass in the query the following fields:
limit, offset, search but they are NOT mandatory, by default limit is 30 and offset is 0. the search is by the columns:  id, uuid, event_name, client_name

> **GET** http://localhost:3001/bid


Result:
 ```json
[
  {
    "id": "49377fc9-4767-11ec-ad81-005056c00001",
    "event_type": "פרטי",
    "location": "בתוך הבניין",
    "first_name": "yisrael",
    "last_name": "b",
    "status": "approved",
    "comment": "2021-10-16",
    "total_b_discount": 1600,
    "total_a_discount": 1500,
    "total_discount": 100,
    "currency": "nis",
    "client": "eli",
    "client_email": "eli@gmail.com",
    "event_name": "intel",
    "event_date": "2021-10-15T21:00:00.000Z",
    "max_participants": 500,
    "min_participants": 0,
    "created_at": "2021-11-17T05:29:07.000Z",
    "updated_at": "2021-11-17T05:29:07.000Z"
	}
]
```

### get Bid by id
* You need to pass a token 


> **GET** http://localhost:3001/bid/:id


Result:
 ```json
  {
  "id": "49377fc9-4767-11ec-ad81-005056c00001",
  "event_type": "פרטי",
  "location": "בתוך הבניין",
  "first_name": "yisrael",
  "last_name": "b",
  "status": "approved",
  "comment": "2021-10-16",
  "total_b_discount": 1600,
  "total_a_discount": 1500,
  "total_discount": 100,
  "currency": "nis",
  "client": "eli",
  "client_email": "eli@gmail.com",
  "event_name": "intel",
  "event_date": "2021-10-15T21:00:00.000Z",
  "max_participants": 500,
  "min_participants": 0,
  "created_at": "2021-11-17T05:29:07.000Z",
  "updated_at": "2021-11-17T05:29:07.000Z"
}
```

### update Bid by id

* You need to pass a token 

> **PUT** http://localhost:3001/bid/:id


update a bid 
For that, you'll need to send request with the following parameters:
all of them are not requierd but it can't be empty

> - **bid_num (number)**
> - **event_type (number)** this is event_type_id
> - **location (number)** this is location_id
> - **user (number)** this is user_id
> - **event_date (timestamp)**  2021-10-10
> - **event_comment (string)** 
> - **client_id (string)** 
> - **event_name (string)** 
> - **max_participants (number)** 
> - **min_participants (number)** 
> - **total_b_discount (number)** 
> - **total_a_discount (number)** 
> - **total_discount (number)** 
> - **currency (enum)** 'nis'/'usd'
> - **status (enum)** 'draft'/'sent'/'approved'


```json
{
    "bid": {
        "event_type": "1",
        "location": "1",
        "user": "1e236f85-1312-11ec-97b5-005056c00001",
        "event_date": "29-10-2021",
        "event_comment": "29-10-2021",
        "client_id": "1e236f84-1312-11ec-97b5-005056c00001",
        "event_name": "intel",
        "max_participants": "500",
        "min_participants": "0",
        "total_b_discount": "1600",
        "total_a_discount": "1500",
        "total_discount": "100",
        "currency": "nis",
        "status": "approved"
    }
}
```

### delete Bid by id
* You need to pass a token 

> **DELETE** http://localhost:3001/bid/:id


For that, you'll need to send request with id

Example: 
 ```json
http://localhost:3001/bid/7772b6ef-1583-11ec-97b5-005056c00001
```



