# HTML

* `GET / StaticPagesController#root`

# API Endpoints
### `users`
* `GET /api/users`
  * returns all users information
* `GET /api/users/:userId`
  * returns a user's show page
* `POST /api/users`
  * register a new user

### `session`
* `POST /api/session`
  * log in user
* `DELETE /api/session`
  * log out user

### `posts`
* `GET /api/posts`
  * return posts (filtered by `data`/`params`)
* `GET /api/posts/:id`
  * return a single post
* `POST /api/posts`
  * create a new post
* `PATCH /api/posts/:id`
  * edit a post
* `DELETE /api/posts/:id`
  * remove a post

### `likes`
* `POST /api/posts/:post_id/likes`
  * like a post
* `DELETE /api/posts/:post_id/likes`
  * unlike a post

### `follows`
* `POST /api/users/:user_id/follows`
  * follow a user
* `DELETE /api/users/:user_id/follows`
  * unfollow a user

### `reblog`
* `POST /api/reblogs`
  * create a reblog
* `PATCH /api/reblogs/:id`
  * edit a reblogged post
* `DELETE /api/reblogs/:id`
  * remove a reblogged post