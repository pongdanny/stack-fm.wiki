## Users
| Column Name | Data Type | Details          |
|-------------|-----------|------------------|
| id          | integer   |  not null, pk    |
| fullname  | string    | not null         |
| username    | string    | not null, unique         |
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