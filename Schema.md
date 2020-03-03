# Database Schema 

## `users`

|   column name     | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `url`             | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `avatar_url`      | string    | not null                  |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
| `column name`     | data type | details                   |


## `posts`

|  column name    | data type | details                        |
|-----------------|-----------|--------------------------------|
| `id`            | integer   | not null, primary key          |
| `author_id`     | integer   | not null, indexed, foreign key |
| `content`       | text      | not null                       |
| `type`          | string    | not null                       |
| `parent_post_id`| integer   | permit null, foreign key       |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

* `author_id` references `users` table
* `parent_post_id` references `posts`table

## `tags` 

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| `id`        | integer   | not null, primary key     |
| `tag`       | string    | not null, indexed, unique |
| `created_at`| datetime  | not null                  |
| `updated_at`| datetime  | not null                  |

## `post_tags` 

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | integer   | not null, primary key          |
| `post_id`   | integer   | not null, indexed, foreign key |
| `tag_id`    | integer   | not null, indexed, foreign key |
| `created_at`| datetime  | not null                       |
| `updated_at`| datetime  | not null                       |

* `post_id` references `posts` table
* `tag_id` references `tags` table


## `likes`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | integer   | not null, primary key          |
| `post_id`   | integer   | not null, indexed, foreign key |
| `user_id`   | integer   | not null, indexed, foreign key |
| `created_at`| datetime  | not null                       |
| `updated_at`| datetime  | not null                       |

* `post_id` references `posts` table
* `user_id` references `users` table


## `Comments`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | integer   | not null, primary key          |
| `post_id`   | integer   | not null, indexed, foreign key |
| `user_id`   | integer   | not null, indexed, foreign key |
| `created_at`| datetime  | not null                       |
| `updated_at`| datetime  | not null                       |

* `post_id` references `posts` table
* `user_id` references `users` table

## `Follows`

|  column name | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `follower_id`| integer   | not null, indexed, foreign key |
| `followee_id`| integer   | not null, indexed, foreign key |
| `follow_type`| string    | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* `follower_id` references `users` table
* `followee_id` references `users` or `tags` tables (polymorphic association)