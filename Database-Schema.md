# Postgres Database Schema

## `users`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`       | string    | not null, indexed, unique |
| `email`          | string    | not null, indexed, unique |
| `password_diges` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`     | datetime  | not null                  |

* index on `username, unique: true`
* index on `email, unique: true` 
* index on `session_token, unique: true` 
* `has_many posts`
* `has_many comments`

<br/>

## `posts`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null     |
| `creator_id`  | integer   | not null, indexed, foreign_key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* index on `creator_id`
* `creator_id` references `users`
* `belongs_to creator` 

<br/>

## `comments`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`           | integer   | not null, primary key          |
| `body`         | string    | not null                       |
| `commenter_id` | integer   | not null, indexed, foreign_key |
| `post_id`      | integer   | not null, indexed, foreign_key |
| `updated_at`   | datetime  | not null                       |
| `created_at`   | datetime  | not null                       |

* `commenter_id` references `users`
* `post_id` references `post`
* `belongs_to commenter`
* `belongs_to post`

## `votes`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`           | integer   | not null, primary key          |
| `amount`         | integer    | not null                       |
| `post_id`      | integer   | not null, indexed, foreign_key |
| `updated_at`   | datetime  | not null                       |
| `created_at`   | datetime  | not null                       |

* `post_id` references `posts`
* `belongs_to post`