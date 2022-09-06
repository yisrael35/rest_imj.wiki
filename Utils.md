
### get all utils 
* You need to pass a token 

> **GET** http://localhost:3001/utils


Result:
```json
{
  "locations": [
    {
      "name": "בתוך הבניין",
      "id": 1
    },
    {
      "name": "גינה",
      "id": 2
    }
  ],
  "event_type": [
    {
      "name": "פרטי",
      "id": 1
    },
    {
      "name": "פנימי",
      "id": 2
    },
    {
      "name": "צילומים",
      "id": 3
    },
    {
      "name": "ציבורי",
      "id": 4
    },
    {
      "name": "קהל רחב.מזומנים בלבד",
      "id": 5
    }
  ]
}
```