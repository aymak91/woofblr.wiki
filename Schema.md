## `users`

| column name | data type | details                                |
| --------------- |:-------------:| -------------------------:|
| `id`              | integer       | not null, primary key     |
| `username`        | string        | not null, indexed, unique |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `posts`
| column name | data type | details                                |
|-------------|-----------|----------------------------------------|
| `id`          | integer   | not null, primary key                  |
| `title`       | string    |                                        |
| `content`     | text      | not null                               |
| `type`        | string    | not null                               |
| `author_id`   | integer   | not null, indexed, foreign key (users) |
| `created_at`  | datetime  | not null                               |
| `updated_at`  | datetime  | not null                               |

* `author_id` references `users`
* index on `author_id`

## `follows`
| column name | data type | details                                |
|-------------|-----------|----------------------------------------|
| `id`          | integer   | not null, primary key                  |
| `followed_id` | integer   | not null, indexed, foreign key (users) |
| `follower_id` | integer   | not null, indexed, foreign key (users) |
| `created_at`  | datetime  | not null                               |
| `updated_at`  | datetime  | not null                               |

* index on `followed_id`
* index on `follower_id`
* `followed_id` references `users`
* `following_id` references `users`

## `likes`
| column name | data type | details                                |
|-------------|-----------|----------------------------------------|
| `id`          | integer   | not null, primary key                  |
| `post_id`     | integer   | not null, indexed, foreign key (posts) |
| `user_id`     | integer   | not null, indexed, foreign key (users) |
| `created_at`  | datetime  | not null                               |
| `updated_at`  | datetime  | not null                               |

* index on `post_id`
* index on `user_id`
* `post_id` references `posts`
* `user_id` references `users`

## `reblogs`
| column name | data type | details                                |
|-------------|-----------|----------------------------------------|
| `id`          | integer   | not null, primary key                  |
| `user_id`     | integer   | not null, indexed, foreign key (users) |
| `post_id`     | integer   | not null, indexed, foreign key (posts) |
| `body`        | text      |                                        |
| `created_at`  | datetime  | not null                               |
| `updated_at`  | datetime  | not null                               |

* index on `post_id`
* index on `user_id`
* `post_id` references `posts`
* `user_id` references `users`