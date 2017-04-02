1. [Get user's social accounts](https://github.com/danilchican/AllIn/wiki/Social-Accounts#get-users-social-accounts)

### List of connected socials:
 1. [Twitter](http://twitter.com)
 2. [Facebook](http://facebook.com/)

## Get user's social accounts

You should send the GET request to server to get social accounts, which attached to user.
You'll get the list of social networks if the user is authenticated or message error.

| Description | Value |
| ----------------- | ---- |
| URL | `/api/socials`  |
| Method | GET |
| Data params | none | 
| Headers | Authorization: `Bearer <token>` |

###Success responses
Returns `socials` by json if the user has any social accounts.

````json
{
  "socials": [
    {
      "id": 1,
      "provider_user_id": "01234567",
      "provider": "twitter"
    },
    {
      "id": 2,
      "provider_user_id": "0123456789012345",
      "provider": "facebook"
    }
  ],
  "code": 200
}
````

OR returns message if the user does not have any social accounts:

````json
{
  "message": "User haven't any socials accounts!",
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
