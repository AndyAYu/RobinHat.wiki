# `User`

***

| column name | data type | details |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `email` | string  | not null, indexed, unique  |
| `name` | string  | not null, indexed  |
| `password_digest` | string  | not null  |
| `session_token` | string  | not null, indexed, unique  |
| `birthday` | date  | not null  |

* index on `email, unique: true`
* index on `name`
* index on `session_token, unique: true`

# `Stocks`

***

| column name  | data type  | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `author_id`  | integer  | not null, indexed, foreign key  |
| `follower_id`  | integer  | not null, indexed, foreign key  |
| `stock_name`  | string  | not null, unique |
| `ticker_name`  | string  | not null, unique |

* index on `follower_id`
* `follower_id` references `user`

# `Watch lists`

| column name  | data type  | details  |
|---|---|---|
| `id`  | integer  | not null, primary key |
| `name`  | string  | not null  |
|   |   |   |