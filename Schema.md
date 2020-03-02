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

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| body        | string    | not null                       |
| author_id   | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* author_id references users
* index on author_id

## `Likes` 

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| post_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* user_id references users
* post_id references posts
* index on [:post_id, :user_id], unique: true

// We don't need a separate index for post_id or user_id because the first index adds it for us.

## `Follows`
### Joins Table on Users 

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| follower_id  | integer   | indexed, foreign key  |
| following_id | integer   | indexed, foreign key  |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |
