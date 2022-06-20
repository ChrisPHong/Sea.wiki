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
| userId | integer | not null, fk |
| imageUrl | text | not null |
| caption | string | |
| favesCount | integer | not null, default 0 |

* `userId` references `Users` table

### `Comments`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| userId | integer | not null, fk |
| photoId | integer | not null, fk |
| comment | string | not null |

* `userId` references `Users` table
* `photoId` references `Photos` table

### `Faves`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| userId | integer | not null, fk |
| photoId | integer | not null, fk |

* `userId` references `Users` table
* `photoId` references `Photos` table