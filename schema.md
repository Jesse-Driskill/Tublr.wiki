# Postgres Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many posts`
+ `has_many likes`
+ `has_many reposts`

## `posts`

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `user_id`         | integer   | not null, primary key     |
| `title`           | string    | not null                  |
| `body`            | string    | not null                  |         
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ `has_many likes`
+ `has_many reposts`
+ `has_many comments`
+ `belongs_to user`

## `comments`

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `user_id`         | integer   | not null, primary key     |
| `post_id`         | integer   | not null, primary key     |
| `body`            | string    | not null                  |         
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ `has_many likes`
+ `has_many replies`
+ `belongs_to user`
+ `belongs_to post`


## `reposts`

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `user_id`         | integer   | not null, primary key     |
| `post_id`         | integer   | not null, primary key     |
| `body`            | string    | not null                  |         
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ `has_many likes`
+ `has_many comments`
+ `belongs_to user`
+ `belongs_to post`