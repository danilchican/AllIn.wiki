1. [Login user](https://github.com/danilchican/AllIn/wiki/Authentication#login-user)
2. [Get user info](https://github.com/danilchican/AllIn/wiki/Authentication#get-user-info)
3. [Logout authenticated user](https://github.com/danilchican/AllIn/wiki/Authentication#logout-authenticated-user)

##Login user

If you want to authenticate user, you should send the POST request to our server with data params.
When user is authenticated you've got the token, which should be used in every following request.

| Description | Value |
| ----------------- | ---- |
| URL | `/api/authenticate`  |
| Method | POST  |
| Data params | `email`, `password`  |

###Success response
Returns json data.

````json
{
    "token": "hash_value",
    "code": 200
}
````

###Error responses

Returns json data with code and error message.

````json
{
    "error": "User credentials are not correct!",
    "code": 401
}
````

OR

````json
{
    "error": "Something went wrong!",
    "code": 500
}
````

## Get user info
To get info about authenticated user, you should send the GET request with `Authorization` header, which value is a valid token.

| Description | Value |
| ----------- | ---- |
| URL | `/api/user`  |
| Method | GET  |
| Data params | none  |
| Headers | Authorization: `Bearer <token>` |


###Success response
Returns json data with user data and code response.

````json
{
    "user": {
          "name": "Vladislav",
          "email": "danilchican@mail.ru",
          "avatar": "https://pp.userapi.com/c639423/v639423739/a0e0/zxc70crk1Y8.jpg",
    },
    "code": 200
}
````

###Error responses

Returns json data with code and error message.

````json
{
    "error": "User not found!",
    "code": 404
}
````

OR

````json
{
    "error": "Something went wrong!",
    "code": 500
}
````

## Logout authenticated user 
To logout user from system, you should send the POST request without any data params. If user is authenticated, then it will be logged out. 

| Description | Value |
| ----------- | ---- |
| URL | `/api/logout`  |
| Method | POST  |
| Data params | none  |
| Headers | Authorization: `Bearer <token>` |

###Success response
Returns json data with success message.

````json
{
    "success": "User is logged off.",
    "code": 200
}
````

OR if post is planned

````json
{
  "status": true,
  "code": 200,
  "message": "Tweet will be posted at 1999-01-01 00:00"
}
````

###Error responses

Returns json data with code and error message.

````json
{
    "error": "Can't logout from server!",
    "code": 401
}
````

OR

````json
{
    "error": "Something went wrong!",
    "code": 500
}