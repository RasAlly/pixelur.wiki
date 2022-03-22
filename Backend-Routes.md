## Backend Routes

### HTML
* `GET /` - `StaticPagesController#root`

### Api Endpoints

### `users`
* `Get /api/users` - returns the user information of displayed posts and for the User Search feature
* `POST /api/users`- sign up

### `session`
* `POST /api/session` - login
* `DELETE /api/session`- logout

### `posts`
* `GET /api/posts` - returns relevant posts(filtered by data/params)
* `GET /api/posts/:id` - returns a post
* `POST /api/posts` - creates a post
* `PATCH /api/posts/:id` - edit a post
* `DELETE /api/posts/:id` - remove a post

### `comments`
* `POST /api/comments` - creates a comment
* `DELETE /api/comments/:id`- deletes a comment

### `votes`
* `POST /api/votes` - upvotes or downvotes a vote