1. [Publish new post to social networks](https://github.com/danilchican/AllIn/wiki/Posting#publish-new-post-to-social-networks)
2. [Get last post of user](https://github.com/danilchican/AllIn/wiki/Posting#get-last-planned-or-not-post)
3. [Get posts by date](https://github.com/danilchican/AllIn/wiki/Posting#get-posts-by-date)


## Publish new post to social networks

You should send the POST request to server to publish new post in social networks. 
You'll get the success response or message error.

| Description | Value |
| ----------------- | ---- |
| URL | `/api/post/store`  |
| Method | POST |
| Data params | `is_plan`(1/0), `body`(text), `socials`(array:id,provider), `date`:"YYYY-mm-dd HH:ii"  | 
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
      "message": "Status is a duplicate or some error message." 
    }
  ],
  "posts": {
    "twitter": {
      "status": false
    }
  }
}
````

## Get last planned (or not) post

You should send the GET request to server to get last post from storage. 

| Description | Value |
| ----------------- | ---- |
| URL | `/api/post/last/{planned?}`  |
| Method | GET|
| Data params | `none` | 
| Headers | Authorization: `Bearer <token>` |
| Comment | The `planned` attribute is not require. Use it only when you want to get the last planned post else you will get the simple latest post. |

### Success response
Returns json data.
Server will return post data if the post has been founded.

````json
{
  "post": {
     "id": 154,
     "body": "Body of the post!",
     "planned": 1,
     "socials": [
        {
           "id": 12,
           "social_post_id": "1480076042064152_1534056993332723",
           "post_id": 18,
           "provider_id": 2,
           "status": 1,
           "provider": "facebook"
        },
        {
           "id": 13,
           "social_post_id": "858667260872974336",
           "post_id": 18,
           "provider_id": 3,
           "status": 1,
           "provider": "twitter"
        },
     ]
  }
}
````

ELSE if hasn't been founded:

````json
{
  "post": null
}
````

## Get posts by date
You should send the GET request to server to get posts by date. 

| Description | Value |
| ----------------- | ---- |
| URL | `/api/posts/find/{date}`  |
| Method | GET |
| Data params | `date`:"YYYY-mm-dd" | 
| Headers | Authorization: `Bearer <token>` |


### Success response
Returns json data.
Server will return posts data if the posts has been founded.

````json
{
  "post": {
     "id": 154,
     "body": "Body of the post!",
     "planned": 1,
     "socials": [
        {
           "id": 12,
           "social_post_id": "1480076042064152_1534056993332723",
           "post_id": 18,
           "provider_id": 2,
           "status": 1,
           "provider": "facebook"
        },
        {
           "id": 13,
           "social_post_id": "858667260872974336",
           "post_id": 18,
           "provider_id": 3,
           "status": 1,
           "provider": "twitter"
        },
     ]
  }
}
````

OR

````json
{
  "posts": null,
  "success": true
}
````


### Error responses

Returns json data with code and error message with header's code 403.

````json
{
  "messages": [
    "Required params are incorrect."
  ],
  "success": false
}
````