
##Authentication

If you want to authenticate user, you should send the POST request to our server with data params.

| Description | Value |
| ----------------- | ---- |
| URL | `/api/authenticate`  |
| Method | `POST`  |
| Data params | `email, password`  |

###Success response
Returns json data with variable, which names `token`.

Success code: `200`.

````
{
    "token": "hash_value"
}
````

## Logout authenticated user 
To logout user from system, you should send the POST request without any data params. If user is authenticated, then will be logged out. 

| Description | Value |
| ----------------- | ---- |
| URL | `/api/logout`  |
| Method | `POST`  |
| Data params | none  |
| Headers | `Bearer <token>`  |

###Success response
Returns json data with success message.

Success code: `200`.

````
{
    "success": "User is logged off."
}
````

