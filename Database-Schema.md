my database schema

## Users

| Column          | Data Type     | Details       |  
| --------------- | ------------- | ------------- |
| id              | integer       | not null,primary key|
| password_digest | string        | not null      |
| session_token   | string        | not null, indexed, unique |
| username            | string        | not null, indexed, unique |
| img_url         | string        |               |
| created_at      | datetime      | not null      |
| updated_at      | datetime      | not null      |

* has many listings
* has many reviews
* has many bookings

## Listings

| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key |
| name          | string        | not null, unique, indexed |
| description   | text          | not null      |
| guests        | integer       | not null      |
| rooms         | integer       | not null      |
| beds          | integer       | not null      |
| bathroom      | integer       | not null      |
| img_url       | text          |       |
| user_id       | integer       | not null, foreign key, indexed |
| created_at    | datetime      | not null      |
| updated_at    | datetime      | not null      |

* belongs to user
* has many reviews
* has many bookings

## Reviews

| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key |
| body        | text          | not null      |
| rating        | integer       | not null      |
| author_id     | integer       | not null, foreign key, indexed |
| listing_id    | integer       | not null, foreign key, indexed |
| created_at    | datetime      | not null      |
| updated_at    | datetime      | not null      |

* belongs to user
* belongs to listing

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

* belongs to user
* belongs to listing