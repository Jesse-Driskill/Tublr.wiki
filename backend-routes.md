# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information of displayed posts and for the User Search feature
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `posts`
+ `GET /api/posts` - returns relevant posts (filtered by `data`/`params`)
+ `GET /api/posts/:id` - returns posts 
+ `POST /api/posts` - creates a posts
+ `PATCH /api/posts/:id` - edit a posts
+ `DELETE /api/posts/:id` - remove a posts

### `likes`
+ `POST /api/likes` - like a post
+ `DELETE /api/likes/:id` - unlike a post

### `comments`
+ `POST /api/comments` - comment on a post
+ `DELETE /api/likes/:id` - delete a comment on a post

Note: likes and comments do not include a `GET` route because we will have these routes render the `api/chirps/show.json.jbuilder` view. See [Sample State](sample-state). 