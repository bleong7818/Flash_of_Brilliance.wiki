Users

| Column Name         | Data Type | Details                   |
|---------------------|-----------|---------------------------|
| id                  | integer   | not null, primary key     |
| email               | string    | not null, indexed, unique |
| classes studying    | string    | not null                  |
| cards in my classes | integer   | not null                  |
| total cards studied | integer   | not null                  |
| decks created       | integer   | not null                  |
| classes created     | integer   | not null                  |
| date of birth       | date      |                           |
| password_digest     | string    | not null                  |
| session_token       | string    | not null, indexed, unique |
| location            | string    |                           |
| school name         | string    |                           |
| company name        | string    |                           |

