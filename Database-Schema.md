## Users
| Column Name | Data Type | Details          |
|-------------|-----------|------------------|
| id          | integer   |  not null, pk    |
| firstName   | string    | not null         |
| lastName    | string    | not null         |
| email       | string    | not null, unique |
| createdAt   | date      | not null         |
| updatedAt   | date      | not null         |

## Songs
| Column Name | Data Type | Details          |
|-------------|-----------|------------------|
| id          | integer   |  not null, pk    |
| songName    | string    | not null         |
| artistName  | string    | not null, unique |
| albumName   | string    | not null         |