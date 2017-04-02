## Publish new post to social networks

You should send the POST request to server to publish new post in social networks. 
You'll get the success response or message error.

| Description | Value |
| ----------------- | ---- |
| URL | `/api/post/store`  |
| Method | POST |
| Data params | `is_plan`(bool), `body`(text), `socials`(array:id,provider), `date`:"Y-m-d H:i"  | 
| Headers | Authorization: `Bearer <token>` |


### Success response
Returns json data.

````json
{
  "status": true,
  "code": 200,
  "message": "Your post was published!",
  "posts": {
    "facebook": {
      "status": true
    },
    "twitter": {
      "status": true
    }
  }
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

### Error responses

Returns json data with code and error message.

````json
{
  "message": "The given data failed to pass validation.",
  "status_code": 500
}
````

OR

````json
{
  "status": false,
  "code": 400,
  "errors": [
    {
      "message": "Status is a duplicate." // or other error message
    }
  ],
  "posts": {
    "twitter": {
      "status": false
    }
  }
}
````