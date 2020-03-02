# HTML
* `GET / StaticPagesController#root`

# API Endpoints
### `users`
* `GET /api/users` - returns relevant users (filtered by data/params)
* `GET /api/users/:id` - returns single user information
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `posts`
* `GET /api/posts` - returns relevant posts (filtered by data/params)
* `GET /api/posts/:id` - returns single post
* `POST /api/posts` - create post
* `PATCH /api/posts/:id` - edit post
* `DELETE /api/posts/:id` - remove a post
* `GET /api/users/:id/posts` - returns posts made by relevant user
* `GET /api/tag/:id/posts` - returns posts with relevant tag

### `tags`
* `GET /api/tag/:id` - returns relevant tag

### `likes`
* `POST /api/posts/:post_id/likes` - like a post
* `DELETE /api/posts/:post_id/likes` - unlike a post

### `follows`
* `GET /api/users/:user_id/follows` - returns user's followers and followees
* `POST /api/users/:user_id/follows` - follow a user
* `DELETE /api/users/:user_id/follows` - unfollow a user
* `POST /api/tags/:tag_id/follows` - follow a tag
* `DELETE /api/tags/:tag_id/follows` - unfollow a tag
