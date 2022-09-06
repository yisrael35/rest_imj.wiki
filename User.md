

### create a new user 

* You need to pass a token 

> **POST** http://localhost:3001/user


* Only admin can create a new user

create a new user 
For that, you'll need to send request with the following parameters:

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

### get all user 
* You need to pass a token 
* only admin have permission

You can also pass in the query the following fields:
limit, offset, search but they are NOT mandatory, by default limit is 30 and offset is 0. the search is by the columns:  first_name, last_name

> **GET** http://localhost:3001/user


Result:
 ```json
[
  {
    "id": "1e236f85-1312-11ec-97b5-005056c00001",
    "username": "y@gmail.com",
    "first_name": "yisrael",
    "last_name": "bar",
    "email": null,
    "phone": null,
    "level": 1,
    "last_login": null,
    "is_active": 1,
    "created_at": "2021-09-11T15:08:27.000Z",
    "updated_at": "2021-09-11T15:08:27.000Z"
  },
]
```

### get user by id
* You need to pass a token 


> **GET** http://localhost:3001/user/:id


Result:
 ```json
  {
    "id": "1e236f85-1312-11ec-97b5-005056c00001",
    "username": "y@gmail.com",
    "first_name": "yisrael",
    "last_name": "bar",
    "email": null,
    "phone": null,
    "level": 1,
    "last_login": null,
    "is_active": 1,
    "created_at": "2021-09-11T15:08:27.000Z",
    "updated_at": "2021-09-11T15:08:27.000Z"
  }
```

### update user by id

* You need to pass a token 

> **PUT** http://localhost:3001/user/:id


update a user 
For that, you'll need to send request with the following parameters:
all of them are not requierd but it can't be empty

> - **first_name (string)**
> - **last_name (string)**
> - **username (string)**
> - **password (string)**
> - **level (int)** (only admin can update it)
> - **email (string)** 
> - **phone (string)** 

 ```json
{
    "first_name": "yisrael",
    "last_name": "bar",
    "username":"ybar",
    "password":"12345678",
	  "email":"12345678",
 		"phone":"12345678"
}
```

### delete user by id
* You need to pass a token 

it's make the user not active but not delete him from db
> **DELETE** http://localhost:3001/user/:id


For that, you'll need to send request with id

Example: 
 ```json
http://localhost:3001/user/7772b6ef-1583-11ec-97b5-005056c00001
```



