# `users`

***

| column name | data type | details |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `email` | string  | not null, indexed, unique  |
| `name` | string  | not null, indexed  |
| `password_digest` | string  | not null  |
| `session_token` | string  | not null, indexed, unique  |
| `birthday` | string  | not null  |
| `funds` | float | not null |

* index on `email, unique: true`
* index on `name`
* index on `session_token, unique: true`

# `stocks`

***

| column name  | data type  | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `stock_name`  | string  | not null, unique |
| `stock_ticker` | string | not null, unique |
| `stock_currentPrice`| string | not null |
| `stock_companyInfo` | string | not null | 
| `ticker_name`  | string  | not null, unique |

* index on `id, unique: true`

# `watchlists`

| column name  | data type  | details  |
|---|---|---|
| `id`  | integer  | not null, primary key |
| `user_id` | integer | not null |
| `stock_id` | integer | not null |
| `name`  | string  | not null  |
|   |   |   |