## Users

| column name     | data type     | details                   |
| --------------- |:-------------:| -------------------------:|
| id              | integer       | not null, primary key     |
| username        | string        | not null, indexed, unique |
| email           | string        | not null, indexed, unique |
| password_digest | string        | not null                  |
| session_token   | string        | not null, indexed, unique |
| created_at      | datetime      | not null                  |
| updated_at      | datetime      | not null                  |

## Posts
| column name | data type | details                                |
|-------------|-----------|----------------------------------------|
| id          | integer   | not null, primary key                  |
| title       | string    |                                        |
| content     | text      | not null                               |
| type        | string    | not null                               |
| author_id   | integer   | not null, indexed, foreign key (users) |
| created_at  | datetime  | not null                               |
| updated_at  | datetime  | not null                               |

## Follows
| column name | data type | details                                |
|-------------|-----------|----------------------------------------|
| id          | integer   | not null, primary key                  |
| followed_id | integer   | not null, indexed, foreign key (users) |
| follower_id | integer   | not null, indexed, foreign key (users) |
| created_at  | datetime  | not null                               |
| updated_at  | datetime  | not null                               |

## Likes
| column name | data type | details                                |
|-------------|-----------|----------------------------------------|
| id          | integer   | not null, primary key                  |
| post_id     | integer   | not null, indexed, foreign key (posts) |
| user_id     | integer   | not null, indexed, foreign key (users) |
| created_at  | datetime  | not null                               |
| updated_at  | datetime  | not null                               |

## Reblogs
| column name | data type | details                                |
|-------------|-----------|----------------------------------------|
| id          | integer   | not null, primary key                  |
| author_id   | integer   | not null, indexed, foreign key (users) |
| user_id     | integer   | not null, indexed, foreign key (users) |
| post_id     | integer   | not null, indexed, foreign key (posts) |
| body        | text      |                                        |
| created_at  | datetime  | not null                               |
| updated_at  | datetime  | not null                               |