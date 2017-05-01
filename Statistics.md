## Get statistics of likes by a week

You should send the GET request without any params to server to get likes statistics of your posts in social networks by a week. 
You'll get the success response or message error.

| Description | Value |
| ----------------- | ---- |
| URL | `/api/statistics/likes`  |
| Method | GET|
| Data params | none | 
| Headers | Authorization: `Bearer <token>` |


### Success response
Returns json data.

````json
{
  "2017-04-25": {
    "twitter": 1
  },
  "2017-04-30": {
    "twitter": 2
  },
  "2017-05-01": {
    "facebook": 0,
    "twitter": 2
  }
}
````

OR if you haven't any posts you'll get the response `[]` that means empty array 

````json
[]
````
