### `Users`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| first_name | string | not null |
| last_name | string | not null |
| email | string | not null, unique |
| hashedPassword | string | not null, BINARY |
| init_balance | float | not null |
| curr_balance | float | not null |
| created_at | timestamp | not null |
| updatedAt | timestamp | not null |

### `Watchlists`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| userId | integer | not null, fk |
| imageUrl | text | not null |
| caption | string | |
| favesCount | integer | not null, default 0 |
| created_at | timestamp | not null |
| updatedAt | timestamp | not null |

* `userId` references `Users` table

### `Comments`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| userId | integer | not null, fk |
| photoId | integer | not null, fk |
| comment | string | not null |
| created_at | timestamp | not null |
| updatedAt | timestamp | not null |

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