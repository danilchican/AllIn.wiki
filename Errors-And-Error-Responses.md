There are errors, which may to be returned instead of expected data.

The list of errors codes and their description:

| Description | Code |
| ----------------- | ---- |
| Can't logout from server! | 401  |
| User not found! | 404  |
| Something went wrong! | 500  |

## Error example response
If server returns some error, you can handle it by getting error's value from response. Every error has response like below:

````
{
    "error": "Hey, what do you think you are doing!?"
}
````