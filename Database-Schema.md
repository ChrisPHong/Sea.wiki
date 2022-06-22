![Sea-DB](https://user-images.githubusercontent.com/90019010/174916241-62859b86-6020-4491-aceb-a8a3c6e6851a.png)

### `users`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| first_name | string | not null |
| last_name | string | not null |
| email | string | not null, unique |
| hashedPassword | string | not null, BINARY |
| balance | float | not null |

### `watchlists`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| name | string | not null, unique |
| ticker | string | not null |
| userId | integer | not null, fk |

* `userId` references `users` table

### `watchlist_tickers`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| ticker | string | not null |
| watchlistId | integer | not null, fk |

* `watchlistId` references `watchlists` table

### `transactions`
| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| ticker | string | not null |
| price | float | not null |
| shares | float | not null |
| type | string | not null |
| date | date | not null |
| userId | integer | not null, fk |

* `userId` references `users` table

