# `/watchlist`
### `GET /watchlist/:id`
* A signed in user will be able to have multiple watchlists with multiple stocks inside each watchlist

### `POST /watchlist`
* A signed in user will be able to create a new watchlist to compartmentalize different stock sectors.

### `PUT /watchlist/:id`
* A signed in user will be able to edit their watchlist and remove the associated stocks that are under the specified watchlist.

### `DELETE /watchlist/:id`
* A signed in user will be able to delete an entire watchlist and all of its associated stocks within that watchlist.

# `/users`
### `GET /users/:id`
* A signed in user will only be able to see their own profile and information.

### `PUT /users/:id`
* A signed in user will be able to update their information.

# `/stocks`
### `GET /stocks/search`
* A user will be able to look up any stock based on the name or ticker symbol.

### `GET /stocks/:id`
* A user will be able to look up a stock and its information.



