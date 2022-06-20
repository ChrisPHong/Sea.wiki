![Sea-DB](https://user-images.githubusercontent.com/90019010/174689338-1703efa9-f309-4d45-b7da-fbbd8f7c0477.png)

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

