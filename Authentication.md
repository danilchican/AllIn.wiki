If you want to authenticate user, you should send the POST request to our server with data params.
When user is authenticated you've got the token, which should be used in every following request.

| Description | Value |
| ----------------- | ---- |
| URL | `/api/authenticate`  |
| Method | POST  |
| Data params | `email`, `password`  |

###Success response
Returns json data.

````
{
    "token": "hash_value",
    "code": 200
}
````

###Errors response

Returns json data with code and error message.

````
{
    "error": "User credentials are not correct!",
    "code": 401
}
````

OR

````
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
| Headers | `Bearer <token>`  |

###Success response
Returns json data with success message.

````
{
    "success": "User is logged off.",
    "code": 200
}
````

###Errors response

Returns json data with code and error message.

````
{
    "error": "Can't logout from server!",
    "code": 401
}
````

OR

````
{
    "error": "Something went wrong!",
    "code": 500
}