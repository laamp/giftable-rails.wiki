# Database Schema

### `users`

| column name       | data type | details                   |
| ----------------- | --------- | ------------------------- |
| `id`              | integer   | primary key               |
| `email`           | string    | unique, indexed, not null |
| `name`            | string    | not null                  |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | unique, indexed, not null |
| `profile_img`     | string    |                           |
| `timestamps`      | datetime  | not null                  |

### `lists`

| column name  | data type | details                        |
| ------------ | --------- | ------------------------------ |
| `id`         | integer   | primary key                    |
| `title`      | string    | not null                       |
| `owner_id`   | integer   | foreign key, indexed, not null |
| `timestamps` | datetime  | not null                       |

- `owner_id` references `users` table

### `gifts`

| column name   | data type | details                 |
| ------------- | --------- | ----------------------- |
| `id`          | integer   | primary key             |
| `description` | string    | not null                |
| `gift_img`    | string    |                         |
| `purchased`   | boolean   | not null, default false |


