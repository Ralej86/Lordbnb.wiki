# Lordbnb routes

### Frontend routes
* `/login`
* `/signup`
* `/users/:id` - user profile
* `/locations` - homepage/all of the locations
* `/locations/:locationId` - specific location
* `/users/:userId/bookings` - all of the user's upcoming trips


# API Endpoints
## Users
| Method          | Path          | Description |
| --------------- | ------------- |-------------|
| GET             | /api/users    | access a user profile |
| POST            | /api/users    | sign up user |


## Locations
| Method          | Path          | Description |
| --------------- | ------------- | ------------|
| GET             | /api/locations/|  All locations  |
| GET  | /api/locations/:locationId | View specific location  |
| POST           | /api/locations  | create listing |
| PATCH            | /api/locations/:locationId | update listing |

## Reviews
| Method          | Path          | Description |
| --------------- | ------------- |-------------|
| POST            |  /api/reviews |   create review  |
| DELETE          | /api/reviews  |   delete review   |

## Bookings
| Method          | Path          | Description  |
| --------------- | ------------- |--------------|
|  POST           | /api/bookings |  create booking |
| PATCH          | /api/bookings | edit booking |
| DELETE          | /api/bookings | cancel booking |