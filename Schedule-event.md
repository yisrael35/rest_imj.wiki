CRUD actions for Schedule event in IMJ:
<br/>

### create a new Schedule event

* You need to pass a token 

> **POST** http://localhost:3001/schedule_event


Example: 
 ```json
http://localhost:3001/schedule_event
```


create a new schedule event 
For that, you'll need to send request with the following parameters:

> - **event_id OR bid_id**
You don't need to pass bid_id and event_id both, just one
> - **schedule_event (array)**
In schedule_event: will be an object with the following format:
**start_time (time)**
**end_time (time)**
**activity_description (string)**

 ```json
{
  "schedule_event":
  [
    {
      "start_time": "7:00:00",
      "end_time":"10:00:30",
      "activity_description": "3"
    }
   ],
  "bid_id":"324324234"
}
```

### get all schedule events 
* You need to pass a token 

> **GET** http://localhost:3001/schedule_event


Result:
 ```json
[
  {
    "id": 2,
    "event_id": null,
    "bid_id": 7,
    "start_activity": "10:00:00",
    "end_activity": "12:00:00",
    "description": "ee"
  },
  {
    "id": 3,
    "event_id": null,
    "bid_id": 8,
    "start_activity": "10:00:00",
    "end_activity": "12:00:00",
    "description": "ee"
  }
]
```

### get schedule event by id
* You need to pass a token 


> **GET** http://localhost:3001/schedule_event/:id


Result:
 ```json
{
  "id": 3,
  "event_id": null,
  "bid_id": 8,
  "start_activity": "10:00:00",
  "end_activity": "12:00:00",
  "description": "ee"
}
```

### update schedule event by id

* You need to pass a token 

> **PUT** http://localhost:3001/schedule_event/:id


update a schedule_event 
For that, you'll need to send request with the following parameters:
all of them are not requierd but it can't be empty

**start_time (time)**
**end_time (time)**
**activity_description (string)**

 ```json
 {
      "start_time": "7:00:00",
      "end_time":"10:00:30",
      "activity_description": "3"
    }
```

### delete schedule event by id
* You need to pass a token 

> **DELETE** http://localhost:3001/schedule_event/:id


For that, you'll need to send request with id

Example: 
 ```json
http://localhost:3001/schedule_event/4
```
