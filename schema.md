# Postgres Database Schema

## `users`

| `column name`     | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `genres`

| `column name` | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `genre_type`  | string    | not null, indexed, unique    |
| `description` | string    | not null.             |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

* index on `genre_type, unique: true`

## `video`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null, indexed              |
| `description` | string    | not null                       |
| `rating`      | integer   |                                |
| `liked`       | boolean   |                                |
| `genre_id`    | integer   | not null, indexed, foreign key |
| `my_list_id`  | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* index on `genre_id`
* `genre_id` references `genre`
* index on `my_list_id
* `my_list_id` references `my_list`

## `likes`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `likers_id`  | integer   | not null, indexed, foreign key |
| `video_id`   | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* `likers_id` references `users`
* `video_id` references `videos`
* index on `[:video_id, :user_id], unique: true`

## `my_list`
| column name        | data type | details                        |
|--------------      |-----------|--------------------------------|
| `id`               | integer   | not null, primary key          |
| `video_id`         | integer   | not null, indexed, foreign key |
| `list_owner_id`    | integer   | not null, indexed, foreign key |
| `created_at`       | datetime  | not null                       |
| `updated_at`       | datetime  | not null                       |

* `list_owner_id` references `users`
* `video_id` references `videos`
* index on `[:video_id, :user_id], unique: true`

