# Database Schema 

## `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| url             | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| avatar_url      | string    | not null                  |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
| column name     | data type | details                   |


* Index on `url, unique: true`
* Index on `email, unique: true`
* Index on `session_token, unique: true`

## `Posts`

| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| id             | integer   | not null, primary key          |
| author_id      | integer   | not null, indexed, foreign key |
| user_id        | integer   | not null, foreign key          |
| content        | text      | not null                       |
| type           | string    | not null                       |
| parent_post_id | integer   | permit null, foreign key       |
| created_at     | datetime  | not null                       |
| updated_at     | datetime  | not null                       |

* `poster_id` references `users`
* `parent_post_id` references `posts`

## `Tags` 

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| tag         | string    | not null, indexed, unique |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

* Index on `tag, unique: true`

## `Post_Tags` 

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| post_id     | integer   | not null, indexed, foreign key |
| tag_id      | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* `post_id` references `posts`
* `tag_id` references `tags`
* Index on `[post_id, tag_id], unique: true`


## `Likes`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| post_id     | integer   | not null, indexed, foreign key |
| user_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* `post_id` references `posts`
* `user_id` references `users`
* Index on `[post_id, user_id], unique: true`

## `Comments`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| post_id     | integer   | not null, indexed, foreign key |
| user_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* `post_id` references `posts`
* `user_id` references `users`

## `Follows`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| follower_id | integer   | not null, indexed, foreign key |
| followee_id | integer   | not null, indexed, foreign key |
| follow_type | string    | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* `follower_id` references `users`
* `followee_id` references `users` or `tags` (polymorphic association)