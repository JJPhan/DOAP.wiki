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
| `name`           | string    | not null, indexed, unique      |
| `description`    | text      | not null                       |
| `release_date`   | date      | not null                       |
| `sku`            | string    | not null, indexed, unique      |
| `brand`          | string    | not null, indexed              |
| `colorway`       | string    | not null                       |
| `silhouette`      | string   | not null, indexed              |
| `category`        | string   | not null, indexed              |
| `created_at`     | datetime  | not null                       |
| `updated_at`     | datetime  | not null                       |

* index on `name, unique: true`
* index on `sku, unique: true`
* index on [`brand`, `category`, `silhouette`]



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

* index on `user_id`
* `user_id` references `users`
* index on `sneaker_id`
* `sneaker_id` references `sneaker`


## `shopping_cart`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | integer   | not null, primary key          |
| `user_id`   | integer   | not null, foreign key, indexed, unique |
| `listing_id` | integer   | foreign key, indexed           |
| `created_at`| datetime  | not null                       |
| `updated_at`| datetime  | not null                       |

* index on `user_id, unique: true`
* `user_id` references `users`
* index on `listing_id`
* `listing_id` references `listings`
