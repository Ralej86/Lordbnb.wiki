my database schema

## Users

| Column          | Data Type     | Details       |  
| --------------- | ------------- | ------------- |
| id              | integer       | not null,primary key|
| password_digest | string        | not null      |
| session_token   | string        | not null, indexed, unique |
| name            | string        | not null, indexed |
| email           | string        | not null, indexed, unique |
| img_url         | string        |               |
| created_at      | datetime      | not null      |
| updated_at      | datetime      | not null      |

* has many locations (through user_id)
* has many reviews (through author_id)
* has many bookings (through user_id)

## Locations

| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key |
| name          | string        | not null, unique, indexed |
| description   | text          | not null      |
| price         | integer          | not null      |
| guests        | integer       | not null      |
| rooms         | integer       | not null      |
| beds          | integer       | not null      |
| bathroom      | integer       | not null      |
| latitude   | float          | not null      |
| longitude   | float          | not null      |
| img_url       | text          |       |
| user_id       | integer       | not null, foreign key, indexed |
| created_at    | datetime      | not null      |
| updated_at    | datetime      | not null      |

* belongs to user (through user_id)
* has many reviews (through location_id)
* has many bookings (through location_id)

## Reviews

| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key |
| body        | text          | not null      |
| rating        | integer       | not null      |
| author_id     | integer       | not null, foreign key, indexed |
| location_id    | integer       | not null, foreign key, indexed |
| created_at    | datetime      | not null      |
| updated_at    | datetime      | not null      |

* belongs to user (through author_id)
* belongs to location (through location_id)

## Bookings

| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key |
| cost          | integer       | not null      |
| check_in      | date          | not null      |
| check_out     | date          | not null      |
| guests        | integer       | not null      |
| user_id       | integer       | not null, indexed, foreign_key |
| location_id    | integer       | not null, indexed, foreign_key |
| created_at    | datetime      | not null      |
| updated_at    | datetime      | not null      |

* belongs to user (through user_id)
* belongs to location (through location_id)