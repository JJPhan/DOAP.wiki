# Postgres Database Schema

## `users`

|  column name      | data type | details                   |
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

## `sneakers`
| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| `id`             | integer   | not null, primary key          |
| `name`           | string    | not null, indexed              |
| `description`    | text      | not null                       |
| `release_date`   | date      | not null, indexed              |
| `sku`            | string    | not null, indexed              |
| `brand`          | string    | not null, indexed              |
| `upper_material` | string    | not null, indexed              |
| `main_color`     | string    | not null, indexed              |
| `colorway`       | string    | not null, indexed              |
| `designer`       | string    | indexed                        |
| `silhouette`      | string    | not null, indexed              |
| `nickname`       | string    | indexed                        |
| `category`        | string    | not null, indexed              |
| `user_id`        | integer   | not null, indexed, foreign key |
| `created_at`     | datetime  | not null                       |
| `updated_at`     | datetime  | not null                       |




## `listings`
| column name  | data type | details                         |
|--------------|-----------|---------------------------------|
| `id`         | integer   | not null, primary key           |
| `user_id`    | integer   | not null, foreign key,  indexed |
| `sneaker_id` | integer   | not null, foreign key,  indexed |
| `size`       | float     | not null                        |
| `price`      | integer   | not null                        |
| `created_at` | datetime  | not null                        |
| `updated_at` | datetime  | not null                        |

## `shopping_cart`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | integer   | not null, primary key          |
| `user_id`   | integer   | not null, foreign key, indexed |
| `listing_id | integer   | foreign key, indexed           |
| `created_at`| datetime  | not null                       |
| `updated_at`| datetime  | not null                       |
