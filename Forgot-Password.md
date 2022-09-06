### Forgot Password

> **POST** http://localhost:3001/forgot_password



When user is forgot the password he enter his user name and an email
is been sent to him.
The email contain in the link a token and with this token
he can reset the password.
For that, you'll need to send request with the following parameters:

> - **username (string)**


 ```json
{
    "username":"ybar"
}
```

### Reset Password
* You need to pass a token 

> **put** http://localhost:3001/forgot_password


Result:
 ```json
  {
    "password": "12345678"
  },
```


