![Sea-DB](https://user-images.githubusercontent.com/90019010/174687493-8b150b91-99a5-4ebf-82d7-ac5da5a15aeb.png)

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
| name | string | not null, fk |
| userId | integer | not null, fk |

* `userId` references `Users` table

### `Transactions`
| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| price | float | not null |
| shares | float | not null |
| type | string | not null |
| date | date | not null |
| userId | integer | not null, fk |

* `userId` references `Users` table

