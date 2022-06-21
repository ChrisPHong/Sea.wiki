![Sea-DB](https://user-images.githubusercontent.com/90019010/174914497-02e08808-8790-4375-a07c-fc5dbc3daff5.png)

### `Users`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| first_name | string | not null |
| last_name | string | not null |
| email | string | not null, unique |
| hashedPassword | string | not null, BINARY |
| balance | float | not null |

### `Watchlists`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| name | string | not null, unique |
| ticker | string | not null |
| userId | integer | not null, fk |

* `userId` references `Users` table

### `Transactions`
| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| ticker | string | not null |
| price | float | not null |
| shares | float | not null |
| type | string | not null |
| date | date | not null |
| userId | integer | not null, fk |

* `userId` references `Users` table

