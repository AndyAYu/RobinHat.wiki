## HTML

***

`Get /` `StaticPagesController#root`

## API Endpoints

***

### `users`
* `GET /api/users/:id` - returns details of a single user, their stocks, and watchlists.
* `POST /api/users` - sign up a new user, returns current user information(the new user)
* `PATCH /api/users/:id` - edit a user (only when id is current user)


### `stocks`
* `GET /api/stocks/:id` - returns the information for a single stocks page.
* `GET /api/stocks/search` - custom route, used with query string - searches contents of 
stocks for search string and returns matching stocks with some stock information


### `session`

* `POST /api/session` log in - returns current user information
* `DELETE /api/session` log out 

### `watchlists`

* `GET /api/users/:user_id/watchlists` - returns users information of the stocks in the watchlist
* `POST /api/stocks/:stock_id/watchlists` - Watch a stock
* `DELETE /api/watchlists/:id` - Delete a watchlists