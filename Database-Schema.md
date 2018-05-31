my database schema

## Users

| Column          | Data Type     | Details       |  
| --------------- | ------------- | ------------- |
| id              | integer       | not null,primary key|
| password_digest | string        | not null      |
| session_token   | string        | not null, indexed, unique |
| name            | string        | not null, indexed, unique |
| email           | string        | not null, indexed, unique |
| img_url         | string        | not null      |
| created_at      | datetime      | not null      |
| updated_at      | datetime      | not null      |

## Listings

| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key |
| name          | string        | not null, unique, indexed |
| description   | text          | not null      |
| img_url       | string        | not null      |
| user_id       | integer       | not null, foreign key, indexed |
| created_at    | datetime      | not null      |
| updated_at    | datetime      | not null      |

## Reviews

| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key |
| review        | text          | not null      |
| author_id     | integer       | not null, foreign key, indexed |
| listing_id    | integer       | not null, foreign key, indexed |
| created_at    | datetime      | not null      |
| updated_at    | datetime      | not null      |

## Bookings

| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key |
| cost          | integer       | not null      |
| check_in      | date          | not null      |
| check_out     | date          | not null      |
| guests        | integer       | not null      |
| user_id       | integer       | not null, indexed, foreign_key |
| listing_id    | integer       | not null, indexed, foreign_key |
| created_at    | datetime      | not null      |
| updated_at    | datetime      | not null      |

## Location

| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key |
| listing_id    | integer       | not null, indexed, foreign_key |
| created_at    | datetime      | not null      |
| updated_at    | datetime      | not null      |