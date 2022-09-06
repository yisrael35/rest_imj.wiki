### Create / delete CSV 
The CSV Generator in working on a thread pool in order to not block the main event loop!
<br />

### Create a new CSV file
* You need to pass a token 

> **GET** http://localhost:3001/csv


Table options:   ['user', 'client', 'bid', 'cost', 'event', 'supplier', 'event_type', 'location', 'schedule_event']

To create a new pdf, you'll need to send request with the following parameters:
Required:
> - **table (string)** 

Not required: 
filters:
> - **from_date (date)**
> - **to_date (date)** 

Request:
 ```json
{
   "table":"bid",
   "from_date":"2021-01-14",
   "to_date":"2022-01-14"
}
```

Response:
```json
{
  "file_name": "csv_1644174226635.csv"
}
```
and then you make another request to 
http://localhost:3001/assets/csv_1644174226635.csv

### Delete pdf by file name
* You need to pass a token 

> **DELETE** http://localhost:3001/csv/:file name


For that, you'll need to send request with file name

Example: 
 ```json
http://localhost:3001/csv/csv_1644174226635.csv
```