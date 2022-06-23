![Sea_DB](https://user-images.githubusercontent.com/90019010/175356695-d3b76822-1197-485e-9106-d0b3397c56b1.png)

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

### `company`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| name | string | not null |
| ticker | string | not null |
| description | text | not null |
| ceo | string | not null |
| employees | integer | not null |
| headquarters | string | not null |
| founded | integer | not null |
| base_price | float | not null |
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

