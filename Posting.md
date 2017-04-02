How to post.

## Publish new post to social networks

You should send the POST request to server to publish new post in social networks.
You'll get the success response or message error.

| Description | Value |
| ----------------- | ---- |
| URL | `/api/post/store`  |
| Method | POST |
| Data params | `is_plan`(bool), `body`(text), `socials`(array[id,provider]), `date`:"Y-m-d H:i"  | 
| Headers | Authorization: `Bearer <token>` |