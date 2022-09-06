## Authentication

### Sign-up
- you need to get a token from sign-up and pass in Auth-> Bearer-> Bearer Token   

Register a new user 

For that, you'll need to send request with the following parameters:

> **POST** http://localhost:3001/auth


> - **first_name (string)**
> - **last_name (string)**
> - **username (string)**
> - **password (string)**
> - **level (int)** (not requierd - by default 2 )
> - **email (string)** (not requierd)
> - **phone (string)** (not requierd)

 ```json
{
    "first_name": "yisrael",
    "last_name": "bar",
    "username":"ybar",
    "password":"12345678"
}
```


### Sign-in
You first need to authenticate and get a valid token that you will use later.

> **PUT** http://localhost:3001/auth


For that, you'll need to send request with two parameters:

> - **username (string)**
> - **password (string)**

Request
 ```json
{
    "username":"ybar",
    "password":"12345678"
}
```
> Result:
Now it depend if the 2FA in ON or not,

When the 2FA is OFF:
you will get a "platform token" and you can do all the req to server side with it.

2FA OFF Response:
```json
{
  user: {
    name: 'yisrael - azriel bar',
    id: '1e236f85-1312-11ec-97b5-005056c00001',
    level: 1
  },
  token: 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJkYXRhIjoiY295NWR5d0gyM0dQdHpjaFB2ZGs2Y0ZpWGVqenlXcmNBQUJqWVN0SWMzWT0iLCJhbGdvcml0aG0iOiJIUzI1NiIsImlhdCI6MTY0OTUxMDEyNCwiZXhwIjoxNjQ5NTk2NTI0fQ.hY-mIT0Z49FEC-lY478Z0ejWpqaz1vPZQhllvmbvUdk',
  type: 'platform',
  two_fa_status: 'false'
}
```

When the 2FA is ON:
you will get a "login token" in the result and then you have to make another 2 requests:
1. send_six_digits in order to send a 6 digits code to email or phone
2. validate_six_digits in order to verify the 6 digits that you got, and then you will get "platform token". 
(you cab see below the format of this two requests)

2FA ON Response:
```js
{
  user: {
    name: 'yisrael - azriel bar',
    id: '1e236f85-1312-11ec-97b5-005056c00001',
    level: 1
  },
  token: 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJkYXRhIjoiY295NWR5d0gyM0dQdHpjaFB2ZGs2Y0ZpWGVqenlXcmNBQUJqWVN0SWMzWT0iLCJhbGdvcml0aG0iOiJIUzI1NiIsImlhdCI6MTY0OTUxMDE1MCwiZXhwIjoxNjQ5NTk2NTUwfQ.lTfLJwcbK6H_E-LVY2Vz1wvnrKY-RCaEceWbfvY0MRQ',
  type: 'login',
  phone: '0523*******539',
  email: 'y********@gmail.com'
}
```


### Update 2FA status
You first need to authenticate and get a valid "platform token" that you will put in the header.

> **PUT** http://localhost:3001/auth/two_fa



For that, you'll need to send request with the parameter:

> - **two_fa_status (boolean)**
```js
{
	"two_fa_status": "true"
}
```


### Send six digits
You first need to make a request to sign-in and get a valid "login token" that you need to send in the header

> **POST** http://localhost:3001/auth/send_six_digits


For that, you'll need to send request with the parameter:

> - **send_code_to (string)** values: 'sms','email'
```js
{
	"send_code_to": "sms"
}
```


### Validate six digits
You first need to authenticate and get a valid "login token" that you will use later.

> **PUT** http://localhost:3001/auth


For that, you'll need to send request with the parameter code that you got in the email or phone:

> - **code (string)** 
```js
{
	"code": "123456"
}
```


### Sign-out
> **DELETE** http://localhost:3001/auth


To make the token unvalid 
pass the token in Auth => Bearer Token
