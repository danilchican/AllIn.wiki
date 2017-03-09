There are errors, which may to be returned instead of expected data.

The list of errors codes and their description:

| Description | Code |
| ----------------- | ---- |
| Unauthorized | 401  |
| Forbidden | 403  |
| Not Found | 404  |
| Internal Server Error | 500  |
| Service Temporarily Unavailable | 503  |

## Error example response
If server returns some error, you can handle it by getting error's value from response. Every error has response like below:

````json
{
    "error": "Hey, what do you think you are doing!?"
}
````