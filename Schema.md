# Users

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

# Decklist

| column name | date type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| title       | string    | not null              |
| creator_name       | string    | not null              |
| creator_id  | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

# Deck

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary_key |
| decklist_id  | integer   | not null, foreign_key |
| title        | string    | not null              |
| creator_name | string    | not null              |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |
| sample_cards | string    | not null              |

# Flashcards

| column_name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary_key |
| deck_id     | integer   | not null, foreign_key |
| front_side  | text      | not null              |
| back_side   | text      | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
