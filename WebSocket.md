<h1 align="center"> WebSocket Protocol</h1>

## Login
In order to connect to the ws you need pass the following url: 
* ws://localhost:3020/?token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

A full exmple of the url:

>  ws://localhost:3020/?token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJkYXRhIjoiY295NWR5d0gyM0dQdHpjaFB2ZGs2Y0ZpWGVqenlXcmNBQUJqWVN0SWMzWT0iLCJhbGdvcml0aG0iOiJIUzI1NiIsImlhdCI6MTY0MjE1NzIyNCwiZXhwIjoxNjQyMjQzNjI0fQ.RyIBVxKVbJXEDNBjETPEGvU4vNnWIOiO-h18kgcHatE




In case of Success you will then get a response like this:
```json
{
  "type": "login",
  "error": false,
  "content": "success",
  "code": "200",
  "timestamp": "2022-01-14 17:17:36.235"
}
```


In case of Error you will then get a response like this:
```json
{
  "type": "login",
  "error": true,
  "content": "Unauthorized",
  "code": "401",
  "timestamp": "2022-01-14 17:18:39.922"
}
```


## Events 
### get events
In order to get all event between two dates and get update if something is changing, send the following message.

data content is Not required (by default it's the current month)
* from_date (string-date)
* to_date (string-date)
* search (string)
* status:  pending/approved/canceled (string)

Request:
```js 
{
  "type": "get_events",
  "data": {
    "from_date": "2021-12-01",
    "to_date": "2021-12-31"
  }
}
```



