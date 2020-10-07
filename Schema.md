# Users

| Column Name         | Data Type | Details                   |
|---------------------|-----------|---------------------------|
| id                  | integer   | not null, primary key     |
| email               | string    | not null, indexed, unique |
| date of birth       | date      |                           |
| password_digest     | string    | not null                  |
| session_token       | string    | not null, indexed, unique |
| location            | string    |                           |
| school name         | string    |                           |
| company name        | string    |                           |



# Deck

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary_key |
|creator_id    | integer   | not null, foreign_key |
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

# card_user

| column_name | data type | details               |
|-------------|-----------|-----------------------|
| card_user_id   | integer   | not null, |
| deck_id     | integer   | not null, |
| card_id  | text      | not null              |

# decks_studied_by_users

| column_name | data type | details               |
|-------------|-----------|-----------------------|
| user_id          | integer   | not null, primary_key |
| deck_id     | integer   | not null, foreign_key |

